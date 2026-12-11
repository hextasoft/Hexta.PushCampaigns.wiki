# React (`@hexta/push-campaigns-react`)

## What you'll do

You will add the ready-made campaign pages to a React app: the campaign list, the full-page editor (message per
language, light and dark pictures with a cropper, link, audience with a live count, schedule with quiet hours,
preview, test send) and the delivery report. You will wrap them in `<PushCampaignsProvider>`, connect them to your
router and sign-in, and match your theme. Then you will let a browser receive campaigns with the `useWebPush` hook and
a service worker.

## How this builds on the core module

`@hexta/push-campaigns-react` is built on [`@hexta/push-campaigns-core`](Core-Client), the framework-free half, and
re-exports all of it, so one import is enough.

| The core module gives | The React package adds |
| --- | --- |
| `PushCampaignsClient` (a `fetch` client) | `<PushCampaignsProvider>`, which makes one client for every page and hook under it |
| Editor, audience, report and picture logic | The pages `<CampaignList>`, `<CampaignEditor>`, `<CampaignReport>` and components |
| `subscribeToWebPush` / `unsubscribeFromWebPush` | The `useWebPush` hook |
| Labels and options (`PushCampaignsOptions`) | The same options as provider props, plus the stylesheet |

- **Passing the core in:** the provider builds a `PushCampaignsClient` from `apiBaseUrl`, `headers`, `credentials`
  and `fetch`. If you already have a client, pass it as `client={myClient}`.
- **Calling the core directly:** inside the provider, `usePushClient()` returns that client, with your sign-in headers
  already on it. Use it for your own screens or calls the pages don't make.

## Before you start

- React 18.2 or later, or React 19 (`react` and `react-dom`).
- Any router. The pages never import one; the example below uses React Router 7.
- A server with the campaign endpoints mapped, for example `app.MapPushCampaigns("/api/push")`. See
  [Getting Started](Getting-Started).
- For browser notifications: Web Push set up on the server and its VAPID public key. See [Web Push Setup](Web-Push-Setup).

## Steps

### 1. Install the package

```bash
npm install @hexta/push-campaigns-react
```

`@hexta/push-campaigns-core` comes with it. No router, UI kit, icon set or cropper package is needed.

### 2. Add the provider

```tsx
import { PushCampaignsProvider } from '@hexta/push-campaigns-react';

<PushCampaignsProvider
  apiBaseUrl="/api/push"                                         // where the server mapped MapPushCampaigns(...)
  sender="platform"                                              // or "tenant" (wording only; the server decides access)
  headers={() => ({ Authorization: `Bearer ${auth.token()}` })}  // your own sign-in; asked before every request
>
  {/* pages and components */}
</PushCampaignsProvider>
```

Every page, component and hook must be inside the provider. `GET /config` is loaded once for all of them.

| Prop | Default | What it does |
| --- | --- | --- |
| `apiBaseUrl` | (required) | Prefix of every route, such as `/api/push` or `https://api.example.com/api/push`. |
| `sender` | (required) | `'platform'` or `'tenant'`. |
| `headers` | none | An object, or a function (sync or async) called before each request. |
| `credentials` | `same-origin` | `include` when the API is on another origin and signs in with cookies. |
| `fetch` | global `fetch` | Your own `fetch` wrapper. |
| `client` | made from the above | A ready `PushCampaignsClient` instead. |
| `senderHeader` | `false` | Sends `X-Push-Sender`. Only when one mapping serves both kinds of sender. |
| `labels` | English | Any text by key. |
| `locale`, `dateFormat` | browser | Numbers and dates. Times are always in the server's time zone. |
| `linkResolver`, `tokens`, `largeAudience` | see [Angular](Angular) | Same as the Angular options. |
| `confirm` | built-in `<dialog>` | `(request) => Promise<boolean>`: your own confirmation dialog. |
| `injectStyles` | `true` | Adds the stylesheet as a `<style>` element. See step 7. |

### 3. Connect the pages to your router

The pages ask you to navigate with `onNavigate(to)`, where `to` is `{ page: 'list' }`, `{ page: 'new' }`,
`{ page: 'edit', id }` or `{ page: 'report', id }`. `pushRoutePath(to)` turns it into `''`, `new`, `:id` or
`:id/results`. With `hrefFor`, the pages draw real links.

```tsx
import { CampaignEditor, CampaignList, CampaignReport, pushRoutePath, usePushConfirm, usePushSettings,
  type PushNavigateOptions, type PushRoute } from '@hexta/push-campaigns-react';
import { useEffect, useRef } from 'react';
import { useBlocker, useLocation, useNavigate, useParams } from 'react-router';

const BASE = '/admin/campaigns';
const hrefFor = (to: PushRoute) => `${BASE}/${pushRoutePath(to)}`;

function useGo() {
  const navigate = useNavigate();
  return (to: PushRoute, options?: PushNavigateOptions) => navigate(hrefFor(to), { state: options });
}

export function ListRoute() {
  const notice = (useLocation().state as PushNavigateOptions | null)?.notice;   // for example "Campaign scheduled."
  return <CampaignList onNavigate={useGo()} hrefFor={hrefFor} notice={notice} />;
}

export function ReportRoute() {
  const { id } = useParams();
  return <CampaignReport id={id!} onNavigate={useGo()} hrefFor={hrefFor} />;
}
```

Then add the routes:

```tsx
createBrowserRouter([
  { path: 'admin/campaigns', element: <ListRoute /> },
  { path: 'admin/campaigns/new', element: <EditorRoute /> },
  { path: 'admin/campaigns/:id', element: <EditorRoute /> },
  { path: 'admin/campaigns/:id/results', element: <ReportRoute /> },
]);
```

### 4. Add the editor with an unsaved-changes check

The editor tells you when it has unsaved changes (`onDirtyChange`). Block navigation while it does:

```tsx
export function EditorRoute() {
  const { id } = useParams();
  const confirm = usePushConfirm();
  const labels = usePushSettings().labels;
  const dirty = useRef(false);                 // a ref: the editor reports "saved" just before it leaves
  const blocker = useBlocker(() => dirty.current);
  useEffect(() => {
    if (blocker.state !== 'blocked') return;
    confirm({ title: labels.unsavedTitle, message: labels.unsavedMessage, confirmLabel: labels.unsavedLeave,
      cancelLabel: labels.unsavedStay, tone: 'danger' }).then((leave) => (leave ? blocker.proceed() : blocker.reset()));
  }, [blocker, confirm, labels]);
  return (
    <CampaignEditor
      key={id ?? 'new'}
      id={id}
      onNavigate={useGo()}
      hrefFor={hrefFor}
      onDirtyChange={(value) => (dirty.current = value)}
      onCreated={(newId) => window.history.replaceState(window.history.state, '', hrefFor({ page: 'edit', id: newId }))}
    />
  );
}
```

`useBlocker` needs a data router (`createBrowserRouter`). With another router, use its own "block navigation" API
from `onDirtyChange`. The editor itself warns when the tab is closed with unsaved changes.

### 5. Change the text (labels)

```tsx
<PushCampaignsProvider apiBaseUrl="/api/push" sender="tenant"
  labels={{ listTitle: 'Offers to customers', appName: 'Example Shop', testSend: 'Send a test to my phone' }}>
```

The keys are in `DEFAULT_PUSH_CAMPAIGN_LABELS`. To translate the pages, pass a full set for the person's language.

### 6. Let a browser subscribe (Web Push)

Inside the provider, `useWebPush` turns browser notifications on and off for the person signed in:

```tsx
import { useWebPush } from '@hexta/push-campaigns-react';

function BrowserNotifications({ vapidPublicKey }: { vapidPublicKey: string }) {
  const push = useWebPush({ vapidPublicKey, serviceWorkerUrl: '/sw.js' });
  if (!push.supported || push.permission === 'denied') return null;
  return (
    <button type="button" disabled={push.busy}
      onClick={() => void (push.subscribed ? push.unsubscribe() : push.subscribe())}>
      {push.subscribed ? 'Turn off notifications' : 'Turn on notifications'}
    </button>
  );
}
```

`subscribe()` asks for permission, registers the service worker and sends `PUT /devices` with the browser's language
and time zone. `unsubscribe()` sends `DELETE /devices`. The hook also returns `error`. Get `vapidPublicKey` from your
app's configuration (the server's `PushCampaigns:WebPush:PublicKey`, which is not secret).

Then add the service worker as `public/sw.js`. It is the same file as on the [Angular](Angular) page (step 8): it
shows the campaign, reports "delivered", and on a tap reports "opened" and opens `data.url`.

### 7. Match your theme

The pages use the same `--hexta-push-*` CSS variables as the Angular pages. Set them on `:root` (and again for your
dark theme). Every class starts with `hpc-`, and every page root has the class `hpc`.

```css
:root {
  --hexta-push-text: var(--app-text);
  --hexta-push-surface: var(--app-surface);
  --hexta-push-primary: var(--app-primary);
}
```

Under a Content Security Policy without inline styles, turn off the `<style>` element and import the file instead:

```tsx
import '@hexta/push-campaigns-react/styles.css';

<PushCampaignsProvider injectStyles={false} apiBaseUrl="/api/push" sender="platform">
```

### 8. Use the hooks for your own screens (optional)

| Hook | Returns |
| --- | --- |
| `usePushConfig()` | `GET /config` as `{ data, error, status, isLoading, reload }` |
| `useCampaigns({ status, page, pageSize })`, `useCampaign(id)` | A page of campaigns, or one |
| `useCampaignReport(id, { refreshMs })` | The report, refreshed every 5 seconds while sending |
| `useRecipients(id, { status, page })` | The people of a report |
| `useAudienceCount(request, { debounceMs })` | `{ count, counting, failed }` |
| `usePushClient()`, `usePushSettings()`, `usePushConfirm()` | The core client, labels and formatting, the confirmation |

Smaller parts are exported too: `<PushPreview>`, `<AudienceBuilder>`, `<ImagePicker>` and `<Cropper>`.

## Check it works

1. Open `/admin/campaigns`. The list loads. A 401 or 403 means `headers` did not carry your sign-in.
2. Click **New campaign**, type a title and text, and watch "About N people" update.
3. Pick a picture that is not 2:1. The cropper opens; the upload is 1024 × 512.
4. Turn on browser notifications, then use **Send a test to me** in the editor. The notification appears.
5. Send a real campaign to yourself and tap it. The report shows it as delivered and opened.

## Common problems

| Problem | What to check |
| --- | --- |
| A hook throws about the provider | The component is not inside `<PushCampaignsProvider>`. |
| The page has no styles | `injectStyles={false}` without importing `styles.css`. |
| Leaving the editor never asks | `useBlocker` needs `createBrowserRouter`; with another router, block from `onDirtyChange`. |
| No browser notification | Permission is blocked, the page is not on https, or `serviceWorkerUrl` points to the wrong file. |
| Delivered stays 0 for browsers | The service worker does not call `/delivered`, or its API address is wrong. |

## Next

- [Core client](Core-Client), [Web Push Setup](Web-Push-Setup), [Campaigns](Campaigns), [Delivery Reports](Delivery-Reports).
- [Package README](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/clients/react/README.md).
