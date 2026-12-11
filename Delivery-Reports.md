# Delivery reports

## What you'll do

You will read how a campaign did: how many people it was meant for, who was skipped and why, how many pushes were
accepted, how many arrived on the device, how many were opened, and what failed. You will also make your apps report
"delivered" and "opened", which is what fills those two numbers. The example is **Example Shop**'s weekend offer.

## Before you start

- Campaigns are set up as in [Campaigns](Campaigns), with `Endpoints:OpenTokenKey` set.
- Your apps or service worker can read the push's data keys. The client packages do the reporting for you:
  [Core client](Core-Client), [Angular](Angular), [React](React), [Flutter](Flutter), [iPhone setup](iPhone-Setup).

## What is counted

Each person in a campaign gets exactly one result, then events may add to it:

| Number | Meaning |
|---|---|
| **targeted** | People who matched the audience when it went out: sent + failed + skipped. |
| **skipped** | Not sent, with a reason (below). |
| **sent** | At least one of the person's devices was accepted by the push service (Firebase, Apple through Firebase, or the browser's push service). |
| **failed** | Every device of the person failed. The reason is the push service's error category. |
| **delivered** | The device said the push arrived. Opening also counts as delivered. Best effort. |
| **opened** | The person tapped the notification. Each person counts once. |
| **actions** | People who did something you report, such as `order-placed`, counted once per person per action name. |

Rates (`deliveredRate`, `openedRate`) are per cent of **sent**, to one decimal place, and `null` when nothing was sent.

### Skip reasons

| Reason | Meaning |
|---|---|
| `optedOut` | The person said no to offers. |
| `notOptedIn` | The sender needs a yes (`RequireOptIn`) and the person never gave one. |
| `noDevice` | No active device of a kind the campaign reaches. |
| `noLanguage` | Devices, but none in a language the campaign's Language condition allows. |
| `weeklyCap` | Already had `WeeklyCap` campaign pushes in 7 days. |
| `tenantCap` | Already had the business's `WeeklyCapPerTenant`. |

Quiet hours never skip anyone (people are held), and a missing translation never skips anyone (they get the default
language).

### Failure reasons

The push service's error category, in camelCase: `tokenNotRegistered`, `invalidToken`, `rateLimited`,
`providerUnavailable`, `networkFailure`, `timeout`, `providerRejected`, `authenticationFailed`,
`authorizationFailed`, `invalidRequest`, `notSupported`, `unknown`. A failed person is not tried again for that
campaign. A `tokenNotRegistered` device is marked inactive and not sent to again until it registers again.

## Steps

1. **Make your app report "delivered".** When a campaign push arrives, read `openToken` and `campaignId` from its
   data and call, with no sign-in:

   ```http
   POST /api/push/delivered
   Content-Type: application/json

   { "campaignId": "3f2a…", "openToken": "<openToken from the push>" }
   ```

   `campaignId` is optional; if sent, it must match the token. The answer is **204**, or **400**
   `The token is not valid for this campaign, or it has expired.` Repeats are ignored: a person is delivered once.

2. **Make your app report "opened"** when the person taps the notification: the same body to `POST /api/push/opened`.

3. **Skip test sends.** Test pushes carry `test` = `"1"` and no `openToken`. Don't report them.

4. **(Optional) Report actions** that matter to you. From your server code (most apps do it here):

   ```csharp
   await events.ReportActionAsync(campaignId, recipientId: "1001", action: "order-placed", cancellationToken);
   ```

   `events` is `IPushCampaignEvents`. Or from a signed-in app: `POST /api/push/actions` with
   `{ "campaignId": "…", "action": "order-placed" }` (at most 100 characters); the campaign must belong to the
   caller's audience, or the answer is 404.

5. **(Optional) Report from C#**, for example when receipts come through your own route:

   ```csharp
   await events.ReportDeliveredByTokenAsync(openToken, campaignId, cancellationToken);
   await events.ReportOpenedByTokenAsync(openToken, campaignId, cancellationToken);
   ```

   Both return `false` when the token is not valid, has expired, names another campaign, or the campaign doesn't
   exist.

6. **Read the report.** As the sender, `GET /api/push/campaigns/{id}/results`. From C#,
   `IPushCampaignService.GetReportAsync(sender, id)` gives the same numbers as `CampaignReport`.

7. **Read the people.** `GET /api/push/campaigns/{id}/results?details=true&status=&page=&pageSize=` (page size 1 to
   500, default 50) or `GET /api/push/campaigns/{id}/results.csv?status=`. `status` is one of `sent`, `delivered`,
   `opened`, `failed`, `skipped`, or empty for everyone.

## The report

```json
{
  "status": "sent",
  "progress": null,
  "state": "done",
  "nextAtUtc": null,
  "archived": false,
  "totals": { "targeted": 4800, "sent": 4000, "delivered": 3100, "opened": 620, "failed": 150, "skipped": 650,
              "actions": 85, "deliveredRate": 77.5, "openedRate": 15.5, "actionsByName": { "order-placed": 85 } },
  "skippedByReason": [ { "reason": "optedOut", "count": 300 }, { "reason": "noDevice", "count": 200 }, { "reason": "weeklyCap", "count": 150 } ],
  "failedByReason": [ { "reason": "tokenNotRegistered", "count": 150 } ],
  "byLanguage": [ { "language": "en", "sent": 2600, "delivered": 2000, "opened": 390, "failed": 100, "deliveredRate": 76.9, "openedRate": 15.0 } ],
  "byDevice": [ { "device": "android", "sent": 3000, "delivered": 2500, "opened": 470, "failed": 120, "deliveredRate": 83.3, "openedRate": 15.7 } ],
  "byDay": [ { "date": "2027-01-16", "sent": 4000, "delivered": 2900, "opened": 540, "failed": 150, "deliveredRate": 72.5, "openedRate": 13.5 } ],
  "byHour": [ { "hourUtc": "2027-01-16T04:00:00Z", "sent": 4000, "delivered": 2400, "opened": 300, "failed": 150, "deliveredRate": 60.0, "openedRate": 7.5 } ]
}
```

- **`state`**: `draft`, `queued` (scheduled, nothing done yet), `sending`, `waiting` (some people are in their quiet
  hours; `nextAtUtc` says when it goes on), `done`, `cancelled`.
- **`progress`**: `{ "done", "total" }` while the campaign is scheduled or sending and its audience has been planned;
  `null` otherwise. Poll the route for live progress.
- **`byLanguage`**: the language each person was sent in. Skipped people are not in it.
- **`byDevice`**: `android`, `ios`, `browser`. A person sent to a phone and a browser counts in both.
- **`byDay`**: days in the configured `TimeZone`. Sends count on the day they were sent; deliveries and opens on the
  day they were **reported**, so a later day can show opens and no sends.
- **`byHour`**: the same by hour in UTC.

The campaign list (`GET /campaigns`) shows `audienceCount`, `sent`, `delivered` and `opened` for each campaign.

## The people list and CSV

```json
{ "items": [ { "name": "Asha", "reference": "1001", "status": "opened", "reason": null,
               "device": "android", "devices": [ "android" ], "language": "hi", "atUtc": "2027-01-16T03:30:12Z" } ],
  "total": 4800, "page": 1, "pageSize": 50 }
```

- `status` is the furthest the person got: `opened`, `delivered`, `sent`, or `failed`, `skipped`.
- The filter `delivered` includes people who opened; `sent` includes everyone sent.
- `reason` is the skip reason or failure category.
- `name` comes from your audience source's `GetDisplayNamesAsync`; `reference` is the recipient id. Device tokens
  never appear.
- The CSV has the columns `Name,Reference,Status,Reason,Device,Language,At`, is UTF-8, and is named
  `campaign-<id>-results.csv`. A cell starting with `=`, `+`, `-` or `@` gets a leading `'` so a spreadsheet won't
  run it as a formula.

## What can't be reported

"Delivered" depends on the device running your code when the push arrives:

- **iPhone**: every campaign push asks iOS to run your notification service extension, which reports delivery. iOS
  may not run it, for example in Low Power Mode or when it runs out of time. See [iPhone setup](iPhone-Setup).
- **Apps that were force-stopped** report nothing.
- **Browsers** report from the service worker.

So `delivered` is a floor, not an exact count. `sent` is exact: the push service accepted it.

## The open token

Every campaign push carries `openToken`: the campaign id, the recipient id and an expiry, signed with HMAC-SHA256
using `Endpoints:OpenTokenKey`. That is why `/opened` and `/delivered` need no sign-in.

- **`Endpoints:OpenTokenKey`** (secret, at least 32 characters): keep it in a secret store or environment variable.
  All servers must use the same key. Changing it makes every token already sent unusable. In Development without a
  key, a temporary key is made per process, so pushes sent before a restart can't be reported.
- **`Endpoints:OpenTokenDays`** (1 to 365, default 30): how long after sending a token is accepted.
- **`Endpoints:ReceiptsPerMinute`** (10 to 100,000, default 300): reports accepted per minute from one network
  address; more get **429** `Too many reports; try again in a minute.` The address is the connection's remote
  address, so behind a proxy or load balancer set up ASP.NET Core's forwarded headers, or all apps share one count.

## How long results are kept

Per-person results and events are kept `Retention:ResultsDays` (7 to 3,650, default 90) after the campaign was sent.
Then the background service (`AddCampaignDispatcherService`) keeps only the campaign's totals and removes the rest.
The report then says `"archived": true` and still shows targeted, sent, failed, delivered and opened; the
breakdowns, the skip and failure reasons, the actions and the people list are gone.

## Worked example: reading Example Shop's weekend offer

Using the report above:

- 4,800 people matched. 650 were skipped: 300 said no, 200 have no device, 150 had two campaigns this week.
- 4,150 were tried: 4,000 accepted, 150 failed because their app was uninstalled (`tokenNotRegistered`). Those 150
  devices are now inactive.
- 3,100 devices reported arrival: 77.5% of 4,000. The rest may still have got it (see above).
- 620 people opened it (15.5%), and 85 placed an order after it.
- To call the people who opened but didn't order, download `results.csv?status=opened`.

## Check it works

1. Send a campaign to yourself (not a test send) and wait for the dispatcher.
2. Your report shows `sent: 1`.
3. When the push arrives, the app calls `/delivered`; the report shows `delivered: 1`.
4. Tap it; the report shows `opened: 1` and your row in `?details=true` says `opened`.

## Common problems

| Message or symptom | Cause and fix |
|---|---|
| 400 `Send the openToken from the push.` | The body has no `openToken`. |
| 400 `The token is not valid for this campaign, or it has expired.` | The key changed, the token is older than `OpenTokenDays`, `campaignId` doesn't match, or it was a test send. |
| 429 `Too many reports; try again in a minute.` | Raise `ReceiptsPerMinute`, or set up forwarded headers behind a proxy. |
| `delivered` is always 0 | The app doesn't call `/delivered`; on iPhone, the notification service extension is missing. |
| Opens stop counting after a deploy | The temporary Development key was used, or servers have different keys. |
| 400 `"lost" is not a status (sent, delivered, opened, failed or skipped).` | Fix the `status` filter. |
| Report has totals only | It is archived (`Retention:ResultsDays`). Export the CSV before then if you need people. |
| Names column is empty | Implement `GetDisplayNamesAsync` in your audience source. |

## Next

- [Campaigns](Campaigns)
- [HTTP API](HTTP-API)
- [Going to production](Going-to-Production): the secret key and several servers.
- Client reporting: [Core client](Core-Client), [Flutter](Flutter), [iPhone setup](iPhone-Setup)
