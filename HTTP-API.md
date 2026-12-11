# HTTP API

**What you'll do:** mount the campaign routes in your ASP.NET Core app, tell the package who is calling, and learn the
routes your editor pages, apps and browsers use. This page is a friendly overview with examples of the most used
routes. The full reference, with every field, is
[docs/http-api.md](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/docs/http-api.md).

## Before you start

- `Hexta.PushCampaigns.AspNetCore` is installed ([Installation](Installation)).
- Your app has authentication and calls `builder.Services.AddAuthorization(...)`. Without it, `MapPushCampaigns`
  stops with `MapPushCampaigns needs authorization: call services.AddAuthorization() (and the application's authentication).`
- Campaigns are registered: `.AddCampaigns(...)`, an audience source and a store ([Campaigns](Campaigns)).

## Mount the routes

1. Register the endpoints with your caller resolver (step 2 writes it):

   ```csharp
   builder.Services.AddPushCampaigns()
       .AddFirebase(builder.Configuration.GetSection("PushCampaigns:Firebase"))
       .AddCampaigns(builder.Configuration.GetSection("PushCampaigns:Campaigns"))
       .AddAudienceSource<MyAudience>()
       .AddEntityFrameworkStore<MyDbContext>()
       .AddCampaignEndpoints<MyCallerResolver>()   // who is calling
       .AddCampaignDispatcherService();            // sends due campaigns in the background
   ```

2. Map them after `UseAuthentication()` and `UseAuthorization()`:

   ```csharp
   app.MapPushCampaigns("/api/push");
   ```

   Or one mapping per kind of sender, when one person can be both a platform admin and a shop owner (recommended then):

   ```csharp
   app.MapPushCampaigns("/api/admin/push", PushSenderKind.Platform);
   app.MapPushCampaigns("/api/shop/push", PushSenderKind.Tenant);
   ```

`MapPushCampaigns` returns the route group, so you can add CORS, rate limiting or OpenAPI tags to it.

## Who is calling: the caller resolver

The package doesn't know your users. You implement `IPushCallerResolver` with two methods:

- `GetSenderAsync`: for the editor routes. Return `PushSender.Platform(userId)` for your own admins,
  `PushSender.Tenant(tenantId, userId)` for a business sending to its customers, or `null` (the route answers 403).
- `GetAudienceMemberAsync`: for the device, preference and action routes. Return who the caller is as a recipient:
  `new PushAudienceMember(AudienceScope.Users, userId)` for your app's users, or
  `AudienceScope.CustomersOf(tenantId)` for one business's customers. `null` answers 403.

```csharp
using System.Security.Claims;
using Hexta.PushCampaigns.AspNetCore;
using Hexta.PushCampaigns.Campaigns;

public sealed class MyCallerResolver : IPushCallerResolver
{
    public ValueTask<PushSender?> GetSenderAsync(HttpContext context, PushSenderKind? requested, CancellationToken cancellationToken)
    {
        var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (userId is null)
        {
            return ValueTask.FromResult<PushSender?>(null);
        }

        if (requested != PushSenderKind.Tenant && context.User.IsInRole("admin"))
        {
            return ValueTask.FromResult<PushSender?>(PushSender.Platform(userId));
        }

        var shopId = context.User.FindFirstValue("shop_id");
        if (requested != PushSenderKind.Platform && shopId is not null && context.User.IsInRole("owner"))
        {
            return ValueTask.FromResult<PushSender?>(PushSender.Tenant(shopId, userId));
        }

        return ValueTask.FromResult<PushSender?>(null);
    }

    public ValueTask<PushAudienceMember?> GetAudienceMemberAsync(HttpContext context, CancellationToken cancellationToken)
    {
        var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);
        return ValueTask.FromResult(userId is null ? null : new PushAudienceMember(AudienceScope.Users, userId));
    }
}
```

`requested` is the kind fixed by the mapping, or the one the caller asked for with the `X-Push-Sender: platform|tenant`
header (or `?sender=`). It is `null` when neither says.

## Who may call what

| Group | Who calls it | Sign-in | Extra check |
|---|---|---|---|
| Editor and reports | Your admin pages (Angular, React or your own) | Required | The resolver must name a sender, and the caller must meet that sender's policy (`Senders:Platform:Policy`, default `PlatformAdmin`; `Senders:Tenant:Policy`, default `TenantAdmin`) |
| Devices, preferences, actions | Your apps and web pages, for the signed-in person | Required | `Endpoints:DevicePolicy` (any signed-in user when empty); the resolver must name an audience member |
| Receipts (`/opened`, `/delivered`) | Apps, the iPhone extension, service workers | **None** | The signed open token from the push; at most `Endpoints:ReceiptsPerMinute` (300) per address per minute |

You must define the policy names in `AddAuthorization`, for example
`options.AddPolicy("PlatformAdmin", policy => policy.RequireRole("admin"))`.

## The routes

All routes are under your prefix (for example `/api/push`).

### Editor and admin

| Method | Route | What it does |
|---|---|---|
| GET | `/config` | Settings the editor needs: languages, limits, quiet hours, dimensions, links |
| GET | `/dimensions/{key}/options` | Values to pick for one audience choice |
| GET | `/festivals?year=` | Festival suggestions (when the calendar is on) |
| GET | `/campaigns?status=&page=&pageSize=` | A page of campaigns (`pageSize` 1–100, default 20) |
| GET | `/campaigns/{id}` | One campaign |
| POST | `/campaigns` | Create a draft → 201 |
| PUT | `/campaigns/{id}` | Change a draft or scheduled campaign; 409 once sending |
| POST | `/campaigns/{id}/schedule` | Schedule now or later; may answer 409 asking to confirm |
| POST | `/campaigns/{id}/cancel` | Cancel; a sending one stops after its current chunk |
| POST | `/campaigns/{id}/duplicate` | Copy as a new draft → 201 |
| DELETE | `/campaigns/{id}` | Delete a draft, or a cancelled campaign that sent nothing → 204 |
| POST | `/campaigns/{id}/test` | Test send: no body = your own devices; `{ "recipientIds": [...] }` = up to 20 people |
| POST | `/audience/count` | How many people and devices an audience reaches now |
| POST | `/images` | Upload a picture (see [Pictures](Pictures)) |

### Reports

| Method | Route | What it does |
|---|---|---|
| GET | `/campaigns/{id}/results` | The delivery report: totals, reasons, by language, device, day and hour |
| GET | `/campaigns/{id}/results?details=true&status=&page=&pageSize=` | A page of people with how far each got (`pageSize` 1–500, default 50) |
| GET | `/campaigns/{id}/results.csv?status=` | The same people as CSV |

See [Delivery-Reports](Delivery-Reports) for what the numbers mean.

### Apps and browsers

| Method | Route | What it does |
|---|---|---|
| PUT | `/devices` | Register this phone or browser → 204 |
| DELETE | `/devices` | Forget this device (only the caller's own) → 204 |
| GET | `/preferences` | `{ offers, language, timeZone }` |
| PUT | `/preferences` | Change only the fields sent; `null` clears |
| POST | `/actions` | Report that the person did a campaign's action → 204 |
| POST | `/opened` | Report a tap, with the push's `openToken` → 204 (no sign-in) |
| POST | `/delivered` | Report arrival, with the push's `openToken` → 204 (no sign-in) |

## Which client uses which routes

| Client | Routes it calls |
|---|---|
| [Core-Client](Core-Client) (`@hexta/push-campaigns-core`, framework-free TypeScript) | All editor and report routes; `PUT`/`DELETE /devices`, `/preferences`, `/opened`, `/delivered` (its Web Push helper registers browsers) |
| [Angular](Angular) (`@hexta/push-campaigns`) | Editor and report routes, through the core's route builder; browser subscribing comes from the core client |
| [React](React) (`@hexta/push-campaigns-react`) | Editor and report routes; `useWebPush` calls `PUT` / `DELETE /devices` |
| [Flutter](Flutter) (`hexta_push`) | `PUT` / `DELETE /devices`, `PUT /preferences`, `POST /opened`, `POST /delivered` |
| iPhone extension ([iPhone-Setup](iPhone-Setup)) | `POST /delivered` |
| Your service worker | `POST /opened`, `POST /delivered` |

`POST /actions` is not called by the packages; most products report actions from their own server code with
`IPushCampaignEvents`.

## Examples

Bodies are JSON (camelCase, at most 256 KB). Times are ISO 8601 UTC. Enum values are lower case.

### GET /config

```http
GET /api/push/config
Authorization: Bearer <token>
```

```json
{
  "sender": "platform",
  "timeZone": "Asia/Kolkata",
  "quietHours": { "from": "21:00", "to": "09:00" },
  "weeklyCap": 2,
  "weeklyCapPerTenant": null,
  "defaultLanguage": "en",
  "languages": [ { "code": "en", "name": "English", "direction": "ltr" } ],
  "text": { "titleMax": 65, "bodyMax": 240 },
  "image": { "maxBytes": 1048576, "maxUploadBytes": 1048576, "aspectRatio": "2:1", "recommendedWidth": 1024,
             "recommendedHeight": 512, "types": [ "image/jpeg", "image/png", "image/webp" ], "upload": true, "processed": false },
  "devices": [ "android", "ios", "browser" ],
  "dimensions": [],
  "links": [ { "key": "offers", "label": "Offers page", "path": "/offers" } ],
  "personalisation": [ { "token": "FirstName", "fallback": "there", "fallbacks": {} } ],
  "confirmAudienceAbove": 1000,
  "festivals": true
}
```

### POST /campaigns

```http
POST /api/push/campaigns
Content-Type: application/json

{
  "name": "Weekend sale",
  "content": [
    { "language": "en", "title": "Hi {FirstName}, 20% off this weekend",
      "body": "Everything at Example Shop, Saturday and Sunday only.",
      "imageKey": "campaigns/2026/12/9f0c4d2e1b7a4c55a1d2e3f4a5b6c7d8.jpg", "link": "offers" }
  ],
  "audience": { "devices": [ "android", "ios" ], "conditions": [] },
  "festival": null
}
```

Answer: **201** with the campaign, `"status": "draft"` and an `id`. Problems answer 400 with every problem listed,
for example `The text in "en" has "{Name}", which is not a personalisation word ({FirstName}).`

### POST /campaigns/{id}/schedule

```http
POST /api/push/campaigns/3f2b…/schedule
Content-Type: application/json

{ "sendAtUtc": "2026-12-20T04:30:00Z" }
```

`"sendAtUtc": null` (or a time in the past) means now. If the audience is bigger than `confirmAudienceAbove`:

```json
{ "status": 409, "detail": "This campaign reaches about 4,210 people. Send again with \"confirm\": true to schedule it.",
  "confirmationNeeded": true, "people": 4210, "devices": 5133 }
```

Show the numbers, then send `{ "sendAtUtc": "...", "confirm": true }`.

### POST /images

```bash
curl -X POST https://api.example.com/api/push/images \
  -H "Authorization: Bearer <token>" \
  -F "file=@sale.jpg" -F "theme=light"
```

```json
{ "key": "campaigns/2026/12/9f0c….jpg", "url": "https://cdn.example.com/campaigns/2026/12/9f0c….jpg",
  "width": 1024, "height": 512, "bytes": 84213, "contentType": "image/jpeg", "theme": "light", "warnings": [] }
```

Put `key` in the campaign's `imageKey` (or `imageKeyDark` for a dark-mode picture).

### PUT /devices

A phone:

```json
{ "token": "<FCM token>", "platform": "android", "language": "ta-IN", "timeZone": "Asia/Kolkata" }
```

A browser sends its subscription instead of a token:

```json
{ "platform": "browser", "language": "en-GB", "timeZone": "Europe/London",
  "subscription": { "endpoint": "https://fcm.googleapis.com/fcm/send/…", "p256dh": "…", "auth": "…" } }
```

Answer: **204**. A field left out keeps what is stored; a field sent as `null` or `""` clears it. Registering again
makes a device active again, even one the push service said was gone.

### POST /opened

```json
{ "campaignId": "3f2b…", "openToken": "<openToken from the push data>" }
```

Answer: **204**, or **400** `The token is not valid for this campaign, or it has expired.`, or **429**
`Too many reports; try again in a minute.` `/delivered` works the same way and counts each person once.

## Errors

Errors are RFC 9457 problem details. ASP.NET Core fills in `type` and `title`.

| Status | When |
|---|---|
| 400 | Invalid input. `errors.campaign` lists every problem; `detail` joins them |
| 403 | Not a sender, sender turned off, policy not met, or not an audience member |
| 404 | No such campaign, also for another sender's campaign |
| 409 | State conflicts (already sending, already sent) and the confirmation above |
| 413 | Body over 256 KB, or a picture over the limit |
| 429 | Too many receipts from one address |
| 501 | Picture upload with no picture store |

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "detail": "The campaign needs a name. The title in \"en\" is empty.",
  "errors": { "campaign": [ "The campaign needs a name.", "The title in \"en\" is empty." ] }
}
```

## Check it works

1. Call `GET /api/push/config` signed in as an admin: you get 200 and the settings.
2. Call it signed in as an ordinary user: you get 403 `You can't send campaigns.`
3. Call `GET /api/push/preferences` as an ordinary user: you get 200.

## Common problems

| Problem | Why | Fix |
|---|---|---|
| Every editor route answers 403 `You can't send campaigns.` | The resolver returned `null`, or the user doesn't meet the sender's policy | Check the resolver and the policy names in `AddAuthorization` |
| 403 `You can't send tenant campaigns.` | The mapping or `X-Push-Sender` asked for a kind the resolver didn't return | Return the kind that was asked for |
| 400 `X-Push-Sender must be platform or tenant.` | The header or `?sender=` has another value | Send `platform` or `tenant` |
| 404 on a campaign you can see in the database | It belongs to another sender (another tenant, or platform vs tenant) | Use the right mapping |
| Device routes answer 403 `You can't receive campaigns.` | `GetAudienceMemberAsync` returned `null` | Return the member for signed-in users |

## Next

- [Pictures](Pictures)
- [Delivery-Reports](Delivery-Reports)
- [Core-Client](Core-Client), [Angular](Angular), [React](React), [Flutter](Flutter)
- [Troubleshooting-and-FAQ](Troubleshooting-and-FAQ)
