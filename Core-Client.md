# Core client (`@hexta/push-campaigns-core`)

## What you'll do

You will install the framework-free TypeScript package that both the Angular and the React pages are built on. You will
create its `fetch` client, point it at the routes your server mapped, and make the main calls: campaigns, audience
count, test send, picture upload, reports, device registration, and the "delivered" and "opened" reports. You will
also see the browser Web Push helper, the picture helpers and the labels. At the end there is a small, complete
example in plain TypeScript that works the same way in Vue, Svelte or any other framework.

Use this page when:

- you build your own screens instead of using the ready-made [Angular](Angular) or [React](React) pages;
- you use Vue, Svelte, plain TypeScript or another framework;
- you use the Angular or React pages but need a call they don't make for you, such as subscribing a browser to Web Push.

## Before you start

- A server with `Hexta.PushCampaigns.AspNetCore` mapped, for example `app.MapPushCampaigns("/api/push")`. See
  [Getting Started](Getting-Started) and [HTTP API](HTTP-API).
- Node.js 18 or later for building. The client and the logic also run in Node 18+ (anything with `fetch`, `FormData`
  and `Intl`). The picture and Web Push helpers need a browser (canvas, service workers).
- The package is ESM only, written in TypeScript (ES2022) with type declarations, and has no runtime dependencies.

## Steps

### 1. Install the package

```bash
npm install @hexta/push-campaigns-core
```

### 2. Create the client

```ts
import { PushCampaignsClient } from '@hexta/push-campaigns-core';

export const push = new PushCampaignsClient({
  apiBaseUrl: '/api/push',                                        // where the server mapped MapPushCampaigns(...)
  headers: () => ({ Authorization: `Bearer ${auth.token()}` }),   // your own sign-in; asked before every request
  credentials: 'same-origin',                                     // 'include' for cookies on another origin
});
```

`auth.token()` stands for your app's own sign-in code. The client options are:

| Option | Default | What it does |
| --- | --- | --- |
| `apiBaseUrl` | (required) | Prefix of every route, such as `/api/push` or `https://api.example.com/api/push`. A trailing slash is fine. |
| `headers` | none | A fixed object, or a function (sync or async) called before every request. Use it for `Authorization`. |
| `credentials` | `same-origin` | The `fetch` credentials mode. Use `include` when the API is on another origin and signs in with cookies. |
| `sender` | `platform` | `'platform'` or `'tenant'`. Only sent when `senderHeader` is on. |
| `senderHeader` | `false` | Sends `X-Push-Sender: <sender>` on every request. Needed only when one mapping serves both kinds of sender. |
| `fetch` | global `fetch` | Your own `fetch` wrapper (or a fake in tests). |

Every method also takes an optional last argument `{ signal }` (an `AbortSignal`) to stop the call.

### 3. Load the editor configuration

```ts
const config = await push.getConfig();   // GET /config: languages, limits, time zone, devices, links...
```

Most helpers below take this `config`.

### 4. Create, save and send a campaign

```ts
import type { CampaignRequest } from '@hexta/push-campaigns-core';

const request: CampaignRequest = {
  name: 'Weekend sale',
  content: [{ language: 'en', title: 'Weekend sale', body: 'Hi {FirstName}, 20% off till Sunday.', imageUrl: null, link: null }],
  audience: { devices: ['android', 'ios', 'browser'], conditions: [] },
  festival: null,
};

const campaign = await push.createCampaign(request);                                 // POST /campaigns
await push.updateCampaign(campaign.id, { ...request, name: 'Weekend sale (final)' }); // PUT /campaigns/{id}
await push.testSend(campaign.id);                       // only to your own devices, never counted
await push.scheduleCampaign(campaign.id, { sendAtUtc: null });   // null = send now (quiet hours still apply)
```

The send time goes only through `scheduleCampaign`, never through create or update. To schedule for later, pass an
ISO 8601 UTC time as `sendAtUtc`. `{FirstName}` is filled in by the server for each person.

### 5. Confirm a large audience

Above the server's `confirmAudienceAbove`, `scheduleCampaign` fails with HTTP 409 until you send `confirm: true`:

```ts
import { confirmationNeeded, problemMessages } from '@hexta/push-campaigns-core';

try {
  await push.scheduleCampaign(id, { sendAtUtc: null });
} catch (error) {
  const needed = confirmationNeeded(error);            // { confirmationNeeded, people, devices } or null
  if (needed && window.confirm(`Send to about ${needed.people} people?`)) {
    await push.scheduleCampaign(id, { sendAtUtc: null, confirm: true });
  } else {
    showErrors(problemMessages(error));                  // the server's own words
  }
}
```

Failures reject with `PushApiError` (`status`, `body`, `problem`). Status `0` means no answer (network). A call you
aborted rejects with `AbortError`; check it with `isAbortError(error)`. `isConflict(error)` is true for any 409.

### 6. Use the other calls

| Area | Methods |
| --- | --- |
| Editor setup | `getConfig()`, `getDimensionOptions(key)`, `getFestivals(year)` |
| Campaigns | `listCampaigns({ status, page, pageSize })`, `getCampaign(id)`, `createCampaign(body)`, `updateCampaign(id, body)`, `scheduleCampaign(id, body)`, `cancelCampaign(id)`, `duplicateCampaign(id)`, `deleteCampaign(id)`, `testSend(id)` |
| Audience | `countAudience({ conditions, devices })` → `{ people, devices, skippedOptedOut, skippedCap }` |
| Pictures | `uploadImage(file, 'light' \| 'dark')` → `{ key, url, warnings? }` (`POST /images`) |
| Report | `getResults(id)`, `getRecipients(id, { status, page, pageSize })`, `downloadResultsCsv(id, status?)` (a `Blob`) |
| Apps and browsers | `registerDevice(body)` (`PUT /devices`), `unregisterDevice(body)` (`DELETE /devices`), `getPreferences()`, `updatePreferences(changes)`, `reportDelivered({ campaignId, openToken })`, `reportOpened({ campaignId, openToken })` |

`listCampaigns` and `getRecipients` return a page: `{ items, total, page, pageSize }`, with `page` from 1. Save the
`key` from `uploadImage` on the campaign as `imageKey` (or `imageKeyDark`), not the `url`.

`PushApiRoutes` builds the same addresses without calling anything, for example `new PushApiRoutes('/api/push').config()`.
`push.get<T>(url)` makes a GET with the same headers, for routes you added yourself.

### 7. Turn on browser notifications (Web Push)

```ts
import { subscribeToWebPush, unsubscribeFromWebPush, webPushSupported } from '@hexta/push-campaigns-core';

button.onclick = async () => {                    // browsers only ask after a click
  const result = await subscribeToWebPush({
    client: push,                                 // its headers carry the person's sign-in
    vapidPublicKey,                               // PushCampaigns:WebPush:PublicKey (not secret)
    serviceWorkerUrl: '/sw.js',                   // your service worker
  });
  // { status: 'subscribed', subscription } | { status: 'denied', permission } | { status: 'unsupported' }
};
```

It asks for permission, registers the service worker, subscribes with the VAPID key (or reuses an existing
subscription) and sends `PUT /devices` with `platform: 'browser'`, the browser's language and its time zone. You can
pass `language`, `timeZone`, `scope` or an existing `registration`. `unsubscribeFromWebPush({ client: push })` sends
`DELETE /devices` and unsubscribes. `currentWebPushSubscription()` tells you whether this browser is subscribed.

The server does not hand out the VAPID public key; your app gets it from its own configuration. The service worker
is yours too. See [Web Push Setup](Web-Push-Setup) and the service worker in [Angular](Angular) page.

### 8. Prepare pictures

Notification pictures are 2:1, drawn at 1024 × 512 (the shape comes from `config.image.aspectRatio`).

```ts
import { checkImageFile, readImageSize, notificationImageRules, planImage, renderToTarget,
  initialCrop, cropToTarget } from '@hexta/push-campaigns-core';

const problem = checkImageFile(file, { maxBytes: config.image.maxUploadBytes ?? config.image.maxBytes });
if (problem) return;                                       // { kind: 'notImage' } or { kind: 'tooBig' }
const rules = notificationImageRules(config.image);        // target 1024 × 512, size limit, types
const size = await readImageSize(file);
const plan = planImage(size, rules);                       // 'asIs' | 'scale' | 'crop'
const ready = plan === 'asIs' ? file
  : plan === 'scale' ? await renderToTarget(file, rules)
  : await cropToTarget(file, initialCrop(size, rules.aspectRatio), rules);  // or the area your cropper chose
if (ready) await push.uploadImage(ready, 'light');
```

Scaled and cropped pictures are JPEG, with quality stepped down from 0.92 to 0.5 until they fit `maxBytes`
(`null` if even 0.5 is too big). To build your own cropper, use `moveCrop`, `resizeCrop`, `clampCrop` and `cropStep`.

### 9. Use the labels and helpers

- `DEFAULT_PUSH_CAMPAIGN_LABELS` holds every English text; `formatLabel('{count} sent', { count: 3 })` fills placeholders.
- `PushSettings(options)` applies your label overrides and formats numbers and dates in the configured time zone.
- `PushNames(config, labels)` gives language, device, status and dimension names.
- Text: `languageDirection`, `countCharacters`, `applyTokens`. Time zone: `zonedToUtcIso`, `utcToZoned`, `isInQuietHours`.
- Editor model: `emptyDraft`, `draftFromCampaign`, `addLanguage`, `removeLanguage`, `validateDraft`,
  `toCampaignRequest`, `toScheduleRequest`, `draftFingerprint` (for "unsaved changes").
- Audience: `availableDimensions`, `newCondition`, `isConditionComplete`, `audienceRequest`.
- Report: `funnel`, `percentOf`, `isReportLive`, `skipReasonLabel`, `failureReasonLabel`, `REPORT_REFRESH_MS`.

## A small end-to-end example (plain TypeScript)

This works as it is in a Vue `setup()`, a Svelte `<script>` or a plain page.

```ts
import { PushCampaignsClient, emptyDraft, validateDraft, toCampaignRequest, toScheduleRequest,
  confirmationNeeded, problemMessages } from '@hexta/push-campaigns-core';

const push = new PushCampaignsClient({ apiBaseUrl: '/api/push', headers: () => ({ Authorization: `Bearer ${token()}` }) });

export async function sendOffer(title: string, body: string): Promise<string[]> {
  const config = await push.getConfig();
  const draft = emptyDraft(config);
  draft.name = title;
  draft.content[config.defaultLanguage] = { ...draft.content[config.defaultLanguage], title, body };

  const problems = validateDraft(draft, config, 'send');
  if (problems.length) return problems.map((problem) => problem.code);

  const count = await push.countAudience({ devices: draft.devices, conditions: [] });
  const campaign = await push.createCampaign(toCampaignRequest(draft, config));
  const schedule = toScheduleRequest(draft, config)!;        // { sendAtUtc: null }: now
  try {
    await push.scheduleCampaign(campaign.id, schedule);
  } catch (error) {
    if (!confirmationNeeded(error)) return problemMessages(error);
    await push.scheduleCampaign(campaign.id, { ...schedule, confirm: true });
  }
  return [`Sent to about ${count.people} people.`];
}
```

## Check it works

1. Call `await push.getConfig()` in the browser console or a test. You get your languages and limits back.
2. Call `await push.listCampaigns()`. You get `{ items, total, page, pageSize }`.
3. A `PushApiError` with status 401 or 403 means the headers did not carry a valid sign-in.

## Common problems

| Problem | What to check |
| --- | --- |
| 401 / 403 on every call | `headers` returns the token, or `credentials: 'include'` for cookies on another origin. |
| `status: 0` | The request got no answer: wrong `apiBaseUrl`, CORS, or the server is down. |
| 501 on `uploadImage` | The server has no picture store registered. See [Pictures](Pictures). |
| 409 on schedule | A large audience needs `confirm: true` (step 5), or the campaign is no longer a draft. |
| `subscribeToWebPush` returns `unsupported` | No service worker or Push API (for example a page not on https, or an old browser). |

## Next

- [Angular](Angular) and [React](React): the ready-made pages on top of this package.
- [Web Push Setup](Web-Push-Setup), [Delivery Reports](Delivery-Reports), [HTTP API](HTTP-API).
- [Package README](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/clients/core/README.md)
