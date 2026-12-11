# Troubleshooting and FAQ

**What you'll do:** find the problem you see in the list below, read why it happens, and apply the fix. Every entry
is a message or behaviour the library really produces. Search this page for the exact text from your log or HTTP
answer. The FAQ at the end answers general questions.

## Before you start

- Turn on the package's logs: `"Logging": { "LogLevel": { "Hexta.PushCampaigns": "Information" } }`. They contain
  counts and ids only, never tokens or message text.
- Open the campaign's delivery report (`GET /campaigns/{id}/results`). Its skip and failure reasons explain most
  "nobody got it" problems ([Delivery-Reports](Delivery-Reports)).

## Start-up

### Start-up fails: `Endpoints.OpenTokenKey must be a secret of at least 32 characters`

- **Why:** the key that signs open tokens is missing or shorter than 32 characters. Only the **Development**
  environment, with `AddCampaignEndpoints` or `AddCampaignDispatcherService`, makes a temporary key instead. Staging,
  Production and every other environment refuse to start. Using `AddCampaigns` without the endpoints package needs
  the key even in Development.
- **Fix:** run `openssl rand -base64 48` and set the result as
  `PushCampaigns__Campaigns__Endpoints__OpenTokenKey` in a secret store or environment variable. See
  [Going-to-Production](Going-to-Production).

### Start-up fails with other `must be between ... (was ...)` messages

- **Why:** a setting is out of range. All campaign settings are checked at start-up and every problem is listed, for
  example `WeeklyCap must be between 1 and 50 (was 0).` or `TimeZone "IST" is not a time zone this machine knows`.
- **Fix:** correct each listed setting. Ranges are in [Configuration-Reference](Configuration-Reference).

### `DefaultLanguage "ta" is not one of Languages.`

- **Why:** the default language must be in `Languages`. With no `Languages` configured, only English (`en`) exists.
- **Fix:** add it to `Languages` with a `Code` and a `Name`, or change `DefaultLanguage`.

### `No push provider is registered.` / `More than one push provider is registered (...)`

- **Why:** campaigns send through a provider. With both Firebase and Web Push, the library needs to know which one is
  the default.
- **Fix:** add `.AddFirebase(...)` and/or `.AddWebPush(...)`. With both, set `PushCampaigns:DefaultProvider` (for example
  `Firebase`) and route browsers with `PushCampaigns:Campaigns:Providers:Browser` = `WebPush`.

### `No Firebase credentials are configured.` / `PushCampaigns:WebPush:PublicKey and ... PrivateKey are required`

- **Why:** the provider's secrets are not set in this environment.
- **Fix:** set `PushCampaigns__Firebase__CredentialJson` (or `CredentialFile`, or `UseApplicationDefaultCredentials`),
  and `PushCampaigns__WebPush__PublicKey`, `PrivateKey` and `Subject`. `... are not a valid VAPID key pair` means the
  two keys are not from the same pair.

### `MapPushCampaigns needs authorization` / `MapPushCampaigns needs .AddCampaigns(...) and .AddCampaignEndpoints<TResolver>()`

- **Fix:** call `builder.Services.AddAuthorization(...)`, and add `.AddCampaigns(...)` and
  `.AddCampaignEndpoints<YourResolver>()` to the `AddPushCampaigns()` chain before `MapPushCampaigns`.

## Pictures

### The push arrives without its picture

- **Why:** nothing on the server fails when a phone can't download the picture; the phone just shows the text. Common
  causes: the address is not public, a firewall or WAF blocks it, the file is bigger than the app's limit (1 MB by
  default), or the network was too slow.
- **Fix:** open the picture address in a private browser window. Open a made-up address in the same folder: **404**
  means requests get through, **403** means something still blocks them. Keep `Image:MaxBytes` at 1 MiB. See
  [Pictures](Pictures).

### Pictures show on Android but never on iPhone

- **Why:** iOS shows a picture only through the app's Notification Service Extension. The extension template accepts
  **JPEG, PNG and GIF**; the server also accepts **WebP** uploads, which the iPhone then drops.
- **Fix:** add the extension ([iPhone-Setup](iPhone-Setup)). Upload JPEG or PNG, or register
  `.AddSkiaSharpImageProcessor()` so every upload is stored as JPEG.

### Upload answers `501 Picture upload is not set up. Use an https address instead.`

- **Fix:** register a store: `.AddLocalFolderImageStore(...)` or `.AddImageStore<YourStore>()`.

### Upload answers 400 or 413

| Message | Fix |
|---|---|
| `The picture is larger than N KB.` (413) | Make it smaller, or add the SkiaSharp processor (uploads up to `MaxUploadBytes`) |
| `Only JPEG, PNG and WebP pictures can be used (checked from the file itself, not its name).` | Renaming a file doesn't change its type; export it as JPEG or PNG |
| `The picture is W × H pixels; use 300 to 2048 pixels wide and at most 2048 high (1024 × 512 is best).` | Resize it, or add the SkiaSharp processor |
| `... phones show 2:1 ..., so its edges may be cut off.` | A warning, or an error with `EnforceAspectRatio`. Crop to 2:1 |
| `The picture is still larger than N KB at the lowest quality; use a simpler picture.` | The processor could not shrink it enough; use a simpler picture |

### A campaign stays "sending" and the log says `Campaign dispatcher run failed (InvalidOperationException)`

- **Why:** the picture store gave an address that is not https (`The picture store must give https addresses.`), or
  its `GetUrlAsync` threw. The run stops; the campaign is retried once its lease (`Dispatcher:LeaseSeconds`, default
  600 seconds) runs out, and fails again until the store is fixed.
- **Fix:** make `GetUrlAsync` return absolute https addresses, and check the store's credentials.

## Nobody (or not everyone) got it

### No push on iPhone

Check these in order:

1. **Tenant campaigns reach only browsers by default.** `Senders:Tenant:Devices` is empty, which means browsers only
   for tenants. Platform campaigns reach Android, iPhone and browsers. Set
   `"Senders": { "Tenant": { "Devices": [ "Android", "Ios", "Browser" ] } }` if shops should reach phones.
2. **The report says `authenticationFailed`.** Firebase answered `ThirdPartyAuthError`: the APNs key is missing or
   wrong in the Firebase project. Upload it in the Firebase console ([Firebase-Setup](Firebase-Setup)).
3. **The person is skipped as `noDevice`.** The iPhone never called `PUT /devices` with `"platform": "ios"`.
4. **Quiet hours.** The person's clock is inside the quiet window; the report shows `state: "waiting"`.

### Browsers stopped receiving after a VAPID key change

- **Why:** a browser subscription is tied to the public key it was made with. After a change, push services answer
  **403**. From version 0.9.2, as long as your new keys haven't worked at that push service yet, the library keeps
  those browsers: the report shows `authenticationFailed`, and the log shows warning 206
  (`Web Push: ... refused ... before this server's VAPID keys had worked there`). Once browsers that subscribed with
  the new key get messages from the same push service, the old subscriptions there are removed (`tokenNotRegistered`,
  device inactive), because they can never receive your messages. (Version 0.9.1 and earlier removed them straight
  away during campaigns.) See [Web Push setup: keep the same keys](Web-Push-Setup#keep-the-same-keys).
- **Fix:** if the change was a mistake, put the old keys back and restart: nothing was lost. If it was on purpose, each
  browser must subscribe again with the new public key and call `PUT /devices`; that makes the device active again.

### Devices were "removed"

- **Why:** when Firebase answers `Unregistered` or `SenderIdMismatch`, or a browser push service answers 404, 410 or a
  single 403, the device is marked **inactive**: kept for the record, never sent to again. Passing problems (rate
  limits, outages, timeouts) never count against a device. `InvalidArgument` from Firebase keeps the device.
- **Fix:** nothing, if the app was removed. A device comes back as soon as the app or browser registers again with
  `PUT /devices`. If many devices disappear at once, check you didn't switch Firebase projects or VAPID keys.

### The campaign waits instead of sending (quiet hours)

- **Why:** quiet hours (default 21:00 to 09:00) apply on **each person's own clock**: their preference, then what
  your app knows, then their device's time zone, then `TimeZone` (default `Asia/Kolkata`). People inside the window
  are held, not dropped. The report shows `state: "waiting"` and `nextAtUtc`; the log says
  `N due campaigns held by quiet hours until ...`.
- **Fix:** this is by design. Change `QuietHours:From` / `To`, or set both to `null` in code
  (`options.QuietHours.From = null; options.QuietHours.To = null;`) to turn quiet hours off. Make sure apps send
  `timeZone` in `PUT /devices`. Test sends ignore quiet hours.

### People skipped as `weeklyCap` or `tenantCap`

- **Why:** a person gets at most `WeeklyCap` (default 2) campaign pushes in any 7 days, across all senders of the same
  kind. A tenant can also send each customer at most `Senders:Tenant:WeeklyCapPerTenant` (default 3). Only campaigns
  that were **sent** to the person count; test sends never count.
- **Fix:** check `POST /audience/count` before scheduling: `skippedCap` shows how many will be left out. Raise
  `WeeklyCap` (1–50) if your users expect more.

### People skipped as `optedOut` or `notOptedIn`

- **Why:** `optedOut`: the person said no (`PUT /preferences { "offers": false }`), which always wins. `notOptedIn`:
  the sender has `RequireOptIn: true` (the default for tenants) and the person never said yes.
- **Fix:** tenant customers must say yes (`{ "offers": true }`) before they get campaigns. Set `RequireOptIn: false`
  only if your users agreed some other way.

### People skipped as `noLanguage`

- **Why:** the campaign has a Language condition and none of the person's devices is in an allowed language.
- **Fix:** widen the Language condition, or remove it. Without it, people get the default language's text.

### Scheduling answers 409 with `confirmationNeeded`

- **Why:** the audience is bigger than `ConfirmAudienceAbove` (default 1,000).
- **Fix:** show the `people` and `devices` numbers to the editor, then send the request again with `"confirm": true`.

## Opens and deliveries

### Opens are not counted

| Cause | How to tell | Fix |
|---|---|---|
| It was a test send | Test pushes carry `test: "1"` and no `openToken` | Expected: test sends are never counted |
| The token expired | `400 The token is not valid for this campaign, or it has expired.` after `OpenTokenDays` (30) | Raise `Endpoints:OpenTokenDays` (1–365) |
| `OpenTokenKey` changed | The same 400 for every push sent before the change; in Development, after each restart | Set a fixed key and never change it |
| Too many reports from one address | `429 Too many reports; try again in a minute.` | Behind a proxy, add forwarded headers so each user has their own address ([Going-to-Production](Going-to-Production)); or raise `ReceiptsPerMinute` |
| The app doesn't report | No requests to `/opened` at all | Pass `openToken` and `campaignId` from the push data to `POST /opened` on tap |

### "Delivered" is lower than "sent"

- **Why:** delivery reports are best effort. iPhones report through the Notification Service Extension, which iOS may
  not run (Low Power Mode, time limits). Browsers report through your service worker. Force-stopped Android apps
  report nothing. Every open also counts as delivered.
- **Fix:** add the iPhone extension and set its delivered address; make your service worker post to `/delivered`.

## Test sends

### A test send shows `there` instead of the person's name

- **Why:** test sends fill `{FirstName}` and other words with their **fallback** (`Fallback`, or `Fallbacks` for the
  language). The facts about a person come from your audience source only when a real campaign is planned.
- **Fix:** nothing. Schedule a campaign to a small audience to see real names.

### `You have no device registered for notifications.` / `None of them has a device registered for notifications.`

- **Why:** the test goes to your own devices (no body) or the chosen people (`recipientIds`), and none has an active
  device in that audience.
- **Fix:** sign in on a phone or browser and allow notifications so it calls `PUT /devices`. Test sends to chosen
  people take 1 to 20 ids (`A test send goes to 1 to 20 people.`).

## Editing campaigns

| Message (HTTP status) | Meaning |
|---|---|
| `A sending campaign can't be changed. Copy it instead.` (409) | Use `POST /campaigns/{id}/duplicate` and edit the copy |
| `A sent campaign can't be cancelled.` (409) | It already finished |
| `A scheduled campaign can't be deleted. Only drafts and cancelled campaigns can.` (409) | Cancel it first |
| `The campaign sent to some people before it was cancelled, so it is kept for the weekly counts and results.` (409) | It can't be deleted; it stays in the list |
| `The campaign needs text in the default language "en".` (400) | Every campaign needs the default language |
| `The link in "en" must be one of the configured links (...) or an https address.` (400) | Add the key to `Links` or use an https address |
| `Pictures by key need a picture store, and none is set up. Use an https address instead.` (400) | Register a picture store |
| `Tenant campaigns are turned off.` (403) | `Senders:Tenant:Enabled` is `false` |

## FAQ

**What is the licence?**
MIT. Copyright (c) 2026 HextaSoft Digital Solutions. You can use it in commercial products.

**Which .NET versions are supported?**
.NET 8, .NET 10 and .NET 11.

**Can I use only Web Push, without Firebase?**
Yes. Register `.AddWebPush(...)` alone; it is built on the .NET base class library with no third-party dependency.
Browsers then need no Firebase at all. You need Firebase only for Android and iPhone apps.

**Can I send single notifications without campaigns?**
Yes. The core package alone gives you `IPushNotificationService.SendAsync(PushNotification.ToDevice(...))`
([Sending-Notifications](Sending-Notifications)).

**Can I use campaigns without Entity Framework Core?**
Yes. Implement `IPushCampaignStore` and register it with `.AddCampaignStore<YourStore>()`. Its status and lease
methods must be atomic, because two servers may call them at the same moment. `AddInMemoryCampaignStore()` exists
for tests and samples only.

**Can businesses on my platform send to their own customers?**
Yes. That is the **tenant** sender. Your resolver returns `PushSender.Tenant(tenantId, userId)`; the engine only
reaches recipients whose tenant id matches, uses `Senders:Tenant` settings (opt-in required and a per-tenant weekly
cap by default), and keeps each tenant's campaigns apart (another tenant's campaign answers 404).

**Can I run the background sender on several servers?**
Yes. Campaigns are leased with an atomic database update, so each campaign is sent by one server at a time. See
[Going-to-Production](Going-to-Production).

**Where do I get help?**
Open an issue on GitHub, or email support@hextasoft.com.

**How do I report a security problem?**
Email support@hextasoft.com privately. Please don't open a public issue for it.

## Next

- [Going-to-Production](Going-to-Production)
- [Configuration-Reference](Configuration-Reference)
- [Delivery-Reports](Delivery-Reports)
- [Home](Home)
