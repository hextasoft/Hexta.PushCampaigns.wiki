# Angular (`@hexta/push-campaigns`)

## What you'll do

You will add the ready-made campaign pages to an Angular app: the campaign list, the full-page editor (message per
language, light and dark pictures with a cropper, link, audience with a live count, schedule with quiet hours,
preview, test send) and the delivery report. You will configure them with `providePushCampaigns(...)`, mount their
routes, connect your sign-in, and match your theme. Then you will let a browser receive campaigns through Web Push,
with a service worker that shows the notification and reports "delivered" and "opened".

## How this builds on the core module

`@hexta/push-campaigns` is built on [`@hexta/push-campaigns-core`](Core-Client), the framework-free half.

| The core module gives | The Angular package adds |
| --- | --- |
| HTTP shapes, route addresses (`PushApiRoutes`) | `PushCampaignsApi`, which makes the calls with Angular's `HttpClient` and `httpResource` |
| Editor, audience, report and picture logic | The pages, the cropper `<hpc-cropper>`, preview, audience builder |
| Labels, options (`PushCampaignsOptions`) | `providePushCampaigns()`, the routes, the unsaved-changes guard |
| A `fetch` client and the Web Push helper | Nothing: call the core for these |

- **You don't pass a core client in.** The Angular pages use `HttpClient`, so your existing HTTP interceptors (sign-in,
  error handling) apply to every request. The options you give `providePushCampaigns()` are the core's
  `PushCampaignsOptions`.
- **Call the core directly** for things the pages don't do: subscribing a browser to Web Push (step 7), or your own
  screens. The core's `PushCampaignsClient` uses `fetch`, not `HttpClient`, so **your interceptors do not apply to
  it**. Give it `headers` (or cookies) yourself.
- The Angular package re-exports the HTTP shapes and some helpers (`languageDirection`, `countCharacters`,
  `applyTokens`, `notificationImageRules`, `planImage`, `funnel`, `percentOf`, `DEFAULT_PUSH_CAMPAIGN_LABELS`,
  `formatLabel`). Everything else comes from `@hexta/push-campaigns-core`.

## Before you start

- Angular 22.2 or later (`@angular/core`, `@angular/common`, `@angular/router`) and `rxjs` 7.8.
- A server with the campaign endpoints mapped, for example `app.MapPushCampaigns("/api/push")`. See
  [Getting Started](Getting-Started).
- For browser notifications: Web Push set up on the server and its VAPID public key. See [Web Push Setup](Web-Push-Setup).
- The site must be served over https (localhost is fine for testing).

## Steps

### 1. Install the packages

```bash
npm install @hexta/push-campaigns @hexta/push-campaigns-core
```

The picture cropper is built in. No other packages, global styles or icon sets are needed.

### 2. Configure the pages

```ts
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { provideRouter, withComponentInputBinding } from '@angular/router';
import { providePushCampaigns } from '@hexta/push-campaigns';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes, withComponentInputBinding()),
    provideHttpClient(withInterceptors([authInterceptor])),   // your own sign-in
    providePushCampaigns({
      apiBaseUrl: '/api/push',     // where the server mapped MapPushCampaigns(...)
      sender: 'platform',          // or 'tenant' (wording only; the server decides access)
    }),
  ],
};
```

The main options (all of them are in the [package README](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/clients/angular/projects/push-campaigns/README.md#configure)):

| Option | Default | What it does |
| --- | --- | --- |
| `apiBaseUrl` | (required) | Prefix of every route, such as `/api/push`. |
| `sender` | (required) | `'platform'` (your own users) or `'tenant'` (a business's customers). |
| `senderHeader` | `false` | Sends `X-Push-Sender` on every request. Only when one mapping serves both kinds of sender. |
| `headers` | none | Extra fixed headers for every request. Your interceptors still apply. |
| `labels` | English | Any text in the pages, by key. |
| `locale`, `dateFormat` | browser | Numbers and dates. Times are always shown in the server's time zone. |
| `linkResolver` | the link's path | What "Opens ..." shows for a configured link. |
| `tokens` | `[{ token: 'FirstName', sample: 'Priya' }]` | Personalisation words and the preview's sample. `[]` hides the hint. |
| `largeAudience` | server's `confirmAudienceAbove`, else 1,000 | Above this, the send confirmation is a warning. |
| `confirm` | built-in `<dialog>` | `(request) => Promise<boolean>`: use your own confirmation dialog. |

### 3. Use your own confirmation dialog (optional)

Pass a function instead of an object. It runs in Angular's injection context, so it can `inject()` your services:

```ts
providePushCampaigns(() => {
  const dialog = inject(ConfirmService);   // your app's own dialog service
  return {
    apiBaseUrl: '/api/push',
    sender: 'platform',
    confirm: (request) => dialog.ask(request),   // request: { title, message, confirmLabel, cancelLabel, tone }
  };
});
```

### 4. Add the routes

```ts
export const routes: Routes = [
  {
    path: 'admin/campaigns',
    canActivate: [adminGuard],     // your own guard
    loadChildren: () => import('@hexta/push-campaigns').then((m) => m.pushCampaignsRoutes),
  },
];
```

| Path | Page |
| --- | --- |
| `''` | `CampaignListPage`: the list with status tabs |
| `new` | `CampaignEditorPage`: a new campaign |
| `:id` | `CampaignEditorPage`: a draft or scheduled campaign (read-only once sending, sent or cancelled) |
| `:id/results` | `CampaignResultsPage`: the delivery report |

You can also put `providePushCampaigns(...)` in the route's own `providers` instead of the app's, so the options load
with the lazy route. Two routes can then have different options, for example `/admin/push` and `/shop/push`:

```ts
{
  path: 'shop/push',
  providers: [providePushCampaigns({ apiBaseUrl: '/api/shop/push', sender: 'tenant' })],
  loadChildren: () => import('@hexta/push-campaigns').then((m) => m.pushCampaignsRoutes),
},
```

Keep `provideHttpClient()` in the app's providers.

### 5. Keep the unsaved-changes guard

The editor routes above already use `pushCampaignsUnsavedChangesGuard`, which asks "Leave this page?" when there are
unsaved changes. The editor also warns when the tab is closed. If you mount `CampaignEditorPage` on your own route,
add the guard yourself:

```ts
{ path: 'offers/:id', component: CampaignEditorPage, canDeactivate: [pushCampaignsUnsavedChangesGuard] }
```

If your app has its own "unsaved changes" interceptor, don't count `POST .../audience/count`, `.../test` or
`.../images` as saves.

### 6. Change the text (labels)

Change any text one key at a time. The keys are in `DEFAULT_PUSH_CAMPAIGN_LABELS`:

```ts
providePushCampaigns({
  apiBaseUrl: '/api/push',
  sender: 'tenant',
  labels: { listTitle: 'Offers to customers', appName: 'Example Shop', testSend: 'Send a test to my phone' },
});
```

To translate the pages, pass a full set of labels for the person's language.

### 7. Let a browser subscribe (Web Push)

The pages don't subscribe browsers. Use the core's helper, from a button click (browsers only ask after a click):

```ts
// browser-push.service.ts
import { Injectable, inject } from '@angular/core';
import { PushCampaignsClient, subscribeToWebPush, unsubscribeFromWebPush, webPushSupported } from '@hexta/push-campaigns-core';

@Injectable({ providedIn: 'root' })
export class BrowserPushService {
  private readonly auth = inject(AuthService);     // your own sign-in service
  // fetch, not HttpClient: give the sign-in header here.
  private readonly client = new PushCampaignsClient({
    apiBaseUrl: '/api/push',
    headers: () => ({ Authorization: `Bearer ${this.auth.token()}` }),
  });

  readonly supported = webPushSupported();

  turnOn(vapidPublicKey: string) {
    return subscribeToWebPush({ client: this.client, vapidPublicKey, serviceWorkerUrl: '/sw.js' });
  }

  turnOff() {
    return unsubscribeFromWebPush({ client: this.client, serviceWorkerUrl: '/sw.js' });
  }
}
```

`turnOn` returns `{ status: 'subscribed' }`, `{ status: 'denied', permission }` or `{ status: 'unsupported' }`. It
registers the browser with `PUT /devices`, with the browser's language and time zone. Get `vapidPublicKey` from your
app's configuration (it is the server's `PushCampaigns:WebPush:PublicKey`, which is not secret).

### 8. Add the service worker

Save this as `public/sw.js` (Angular copies `public/` to the site root). It shows the campaign, reports "delivered",
and on a tap reports "opened" and opens `data.url`, the page the server already worked out for the campaign's link.

```js
const apiBase = '/api/push';   // where the server mapped MapPushCampaigns(...)

function report(kind, data) {
  if (!data || !data.openToken) return Promise.resolve();   // test sends have no token and are never counted
  return fetch(apiBase + '/' + kind, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ campaignId: data.campaignId, openToken: data.openToken }),
  }).catch(() => undefined);
}

self.addEventListener('install', () => self.skipWaiting());
self.addEventListener('activate', (event) => event.waitUntil(self.clients.claim()));

self.addEventListener('push', (event) => {
  const payload = event.data ? event.data.json() : {};
  const notification = payload.notification;
  if (!notification) return;
  const { title, ...options } = notification;
  event.waitUntil(Promise.all([self.registration.showNotification(title || '', options), report('delivered', options.data)]));
});

self.addEventListener('notificationclick', (event) => {
  event.notification.close();
  const data = event.notification.data || {};
  const target = data.url || '/';   // a full https address, or a path such as /plan on this site
  event.waitUntil(Promise.all([report('opened', data), self.clients.openWindow(target)]));
});
```

`/opened` and `/delivered` need no sign-in: the server checks the signed `openToken` in the push. A page has one
service worker per scope; if your app already registers one, add these handlers to it. Angular's own
`@angular/service-worker` does not send these reports.

### 9. Match your theme

The pages are drawn with `--hexta-push-*` CSS variables. Set them on `:root` (and again for your dark theme):

```css
:root {
  --hexta-push-font-family: var(--app-font);
  --hexta-push-text: var(--app-text);
  --hexta-push-surface: var(--app-surface);
  --hexta-push-border: var(--app-border);
  --hexta-push-primary: var(--app-primary);
}
```

The full list (muted text, danger, success, warning, radius, focus ring, shadow, overlay) is in the
[package README](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/clients/angular/projects/push-campaigns/README.md#theming).
The phone previews keep system colours on purpose, with their own light/dark switch.

## Check it works

1. Open `/admin/campaigns`. The list loads. A 401 or 403 means your interceptor did not sign the request.
2. Click **New campaign**, type a title and text, and watch "About N people" update.
3. Pick a picture that is not 2:1. The cropper opens; the upload is 1024 × 512.
4. Turn on browser notifications (step 7), then use **Send a test to me** in the editor. The notification appears.
5. Send a real campaign to yourself and tap it. The report shows it as delivered and opened.

## Common problems

| Problem | What to check |
| --- | --- |
| "Push campaigns are not configured..." | A service was injected where `providePushCampaigns()` is not above it, for example in a root service while the options are on a lazy route. |
| Pages load but Web Push calls get 401 | The core client uses `fetch`: give it `headers`, or use cookies (`credentials`). |
| No notification in the browser | Permission is blocked for the site, the page is not on https, or the service worker is not at the URL you passed. |
| Tap opens the home page | The campaign has no link, or the link key is no longer configured, so there is no `data.url`. |
| Delivered stays 0 for browsers | The service worker does not call `/delivered`, or `apiBase` in `sw.js` is wrong. |

## Next

- [Core client](Core-Client), [Web Push Setup](Web-Push-Setup), [Campaigns](Campaigns), [Delivery Reports](Delivery-Reports).
- [React](React) for the same pages in React. [Going to Production](Going-to-Production) before you ship.
