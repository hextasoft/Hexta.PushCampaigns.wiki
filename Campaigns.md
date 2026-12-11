# Campaigns

## What you'll do

You will add push campaigns to an ASP.NET Core app. A campaign is a message that you write once, in one or more
languages, and that goes out to a chosen group of people at a chosen time. When you finish, your app has the campaign
routes (create, schedule, test, report), a database store for campaigns and devices, and a background sender that
sends campaigns when they are due. The example is an **Example Shop** that sends a weekend offer in English and Hindi.

## Before you start

- An ASP.NET Core app on .NET 8, 10 or 11, with sign-in (authentication) already working.
- One push provider set up: [Firebase setup](Firebase-Setup) for phones, [Web Push setup](Web-Push-Setup) for
  browsers, or both.
- An Entity Framework Core `DbContext` in your app, and the `dotnet-ef` tool for migrations.
- The packages from [Installation](Installation): `Hexta.PushCampaigns.Campaigns`,
  `Hexta.PushCampaigns.EntityFrameworkCore` and `Hexta.PushCampaigns.AspNetCore`.

## What a campaign is

| Part | What it holds |
|---|---|
| Name | A name for your own list (at most 200 characters). People never see it. |
| Texts | One title and body per language. A text in the default language is required. See [Languages, time zones and quiet hours](Languages-Time-Zones-and-Quiet-Hours). |
| Picture | Optional, per language, light and dark. See [Pictures](Pictures). |
| Link | Optional: the key of a configured link (for example `offers`) or an https address. |
| Audience | Conditions on what your app knows about people (state, plan, last active…), and which kinds of device (Android, iPhone, browser). No conditions means everyone the sender reaches. See [Audiences](Audiences). |
| Festival | Optional festival key, such as `diwali`. |
| Schedule | A time to send, or "now". |

### Senders

There are two kinds of sender:

- **Platform**: you, the owner of the app, sending to your app's users (phones and browsers by default).
- **Tenant**: one business in your app, sending to its own customers (browsers by default). By default a customer
  must have said yes to offers first.

Turn either one off in configuration (`Senders:Platform:Enabled`, `Senders:Tenant:Enabled`). See
[Configuration reference](Configuration-Reference).

### Life cycle

The statuses are exactly these five (`CampaignStatus`):

| Status | Meaning | What you can do |
|---|---|---|
| `draft` | Being written. | Change, test, schedule, cancel, copy, delete. |
| `scheduled` | Waiting for its time, or waiting for some people's quiet hours to end. | Change (keeps its time), reschedule, test, cancel, copy. |
| `sending` | Going out now. | Cancel (it stops after the chunk it is on), copy. |
| `sent` | Done. | Copy ("Use again"), read the report. |
| `cancelled` | Stopped. | Copy. Delete only if nothing was sent. |

A scheduled campaign whose time has come is sent by the dispatcher. People inside their quiet hours are held, and the
campaign goes back to `scheduled` until their window ends. When everyone has a result, it becomes `sent`.

## Steps

1. **Add the campaign configuration.** In `appsettings.json`:

   ```json
   {
     "PushCampaigns": {
       "Campaigns": {
         "TimeZone": "Asia/Kolkata",
         "DefaultLanguage": "en",
         "Languages": [
           { "Code": "en", "Name": "English" },
           { "Code": "hi", "Name": "हिन्दी" }
         ],
         "Senders": {
           "Platform": { "Enabled": true, "Policy": "PlatformAdmin" },
           "Tenant": { "Enabled": false, "Policy": "TenantAdmin" }
         },
         "Links": [ { "Key": "offers", "Label": "Offers page", "Path": "/offers" } ]
       }
     }
   }
   ```

   Every other value has a default. The full list is in [Configuration reference](Configuration-Reference).

2. **Set the open-token key.** Every campaign push carries a signed token so apps can report "delivered" and
   "opened". Make a secret of at least 32 characters (for example `openssl rand -base64 48`) and put it in an
   environment variable or a secret store, never in a committed file:

   ```bash
   export PushCampaigns__Campaigns__Endpoints__OpenTokenKey="<your secret>"
   ```

   In the **Development** environment you can skip this: the endpoints package uses a temporary key and logs a
   warning. Every other environment refuses to start without it. Never change the key once campaigns are out.

3. **Add the campaign tables to your DbContext.** Call `ApplyPushCampaigns` in `OnModelCreating`:

   ```csharp
   using Hexta.PushCampaigns.Campaigns;
   using Hexta.PushCampaigns.EntityFrameworkCore;
   using Microsoft.EntityFrameworkCore;

   public sealed class ShopDbContext(DbContextOptions<ShopDbContext> options) : DbContext(options)
   {
       protected override void OnModelCreating(ModelBuilder modelBuilder)
       {
           base.OnModelCreating(modelBuilder);
           modelBuilder.ApplyPushCampaigns(new StorageOptions { Schema = "push", TablePrefix = "Push" });
       }
   }
   ```

   This adds five tables: `PushCampaigns`, `PushResults`, `PushEvents`, `PushDevices` and `PushPreferences`
   (SQLite ignores the schema). `ApplyPushCampaigns()` with no argument uses the same default names. The
   `Storage` section in configuration is **not** read here on its own: pass the names you want.

4. **Add a migration** in your own project and apply it:

   ```bash
   dotnet ef migrations add PushCampaigns
   dotnet ef database update
   ```

5. **Write the audience source.** This one class tells the engine who your users are and what you know about them.
   Follow [Audiences](Audiences), then come back.

6. **Write the caller resolver.** It tells the routes who is calling, as a sender and as a recipient. See
   [The caller resolver and permissions](#the-caller-resolver-and-permissions) below.

7. **Register the services** in `Program.cs`:

   ```csharp
   builder.Services.AddAuthorization(options =>
   {
       options.AddPolicy("PlatformAdmin", policy => policy.RequireRole("admin"));
       options.AddPolicy("TenantAdmin", policy => policy.RequireRole("owner"));
   });

   builder.Services.AddPushCampaigns(builder.Configuration.GetSection("PushCampaigns"))
       .AddFirebase(builder.Configuration.GetSection("PushCampaigns:Firebase"))
       .AddCampaigns(builder.Configuration.GetSection("PushCampaigns:Campaigns"))
       .AddAudienceSource<ShopAudience>()
       .AddEntityFrameworkStore<ShopDbContext>()
       .AddCampaignEndpoints<ShopCallerResolver>()
       .AddCampaignDispatcherService();
   ```

   `AddCampaignDispatcherService` checks for due campaigns every `Dispatcher:IntervalSeconds` (default 60) and
   archives old results once a day. It is safe on several servers. If you prefer your own job runner, leave it out
   and call `IPushCampaignDispatcher.DispatchDueAsync` yourself.

8. **Map the routes** after `UseAuthentication()` and `UseAuthorization()`:

   ```csharp
   app.UseAuthentication();
   app.UseAuthorization();
   app.MapPushCampaigns("/api/push");
   ```

   If one person can be both a platform admin and a tenant owner, map twice with a fixed sender:

   ```csharp
   app.MapPushCampaigns("/api/admin/push", PushSenderKind.Platform);
   app.MapPushCampaigns("/api/shop/push", PushSenderKind.Tenant);
   ```

   Every route is listed in [HTTP API](HTTP-API).

9. **Add the campaign pages** to your web app with the [Core client](Core-Client), [Angular](Angular) or
   [React](React), and register devices from your apps ([Flutter](Flutter), [iPhone setup](iPhone-Setup)).

## The caller resolver and permissions

Each editor request passes three checks, in this order:

1. Your `IPushCallerResolver.GetSenderAsync` returns a sender. `null` means "this person can't send" (HTTP 403).
2. That kind of sender is turned on in configuration.
3. The signed-in user meets the sender's policy (`Senders:Platform:Policy`, default `PlatformAdmin`;
   `Senders:Tenant:Policy`, default `TenantAdmin`). You define these policies with `AddAuthorization`.

The device, preference and action routes use `GetAudienceMemberAsync` and `Endpoints:DevicePolicy` (any signed-in
user when empty). The `/opened` and `/delivered` routes need no sign-in, only the signed token from the push.

```csharp
using System.Security.Claims;
using Hexta.PushCampaigns.AspNetCore;
using Hexta.PushCampaigns.Campaigns;

public sealed class ShopCallerResolver : IPushCallerResolver
{
    public ValueTask<PushSender?> GetSenderAsync(HttpContext context, PushSenderKind? requested, CancellationToken cancellationToken)
    {
        var user = context.User.FindFirstValue(ClaimTypes.NameIdentifier);
        var shopId = context.User.FindFirstValue("shop_id");
        PushSender? sender = null;

        if (requested != PushSenderKind.Tenant && context.User.IsInRole("admin"))
        {
            sender = PushSender.Platform(user);
        }
        else if (requested != PushSenderKind.Platform && context.User.IsInRole("owner") && !string.IsNullOrEmpty(shopId))
        {
            sender = PushSender.Tenant(shopId, user);
        }

        return ValueTask.FromResult(sender);
    }

    public ValueTask<PushAudienceMember?> GetAudienceMemberAsync(HttpContext context, CancellationToken cancellationToken)
    {
        var user = context.User.FindFirstValue(ClaimTypes.NameIdentifier);
        if (string.IsNullOrEmpty(user))
        {
            return ValueTask.FromResult<PushAudienceMember?>(null);
        }

        // A shop's customer signs in with a "shop_id" claim; the application's own users have none.
        var shopId = context.User.FindFirstValue("shop_id");
        var scope = string.IsNullOrEmpty(shopId) || context.User.IsInRole("owner")
            ? AudienceScope.Users
            : AudienceScope.CustomersOf(shopId);
        return ValueTask.FromResult<PushAudienceMember?>(new PushAudienceMember(scope, user));
    }
}
```

The claim names (`shop_id`, the roles) are examples; use what your sign-in gives. `requested` is the kind fixed by
`MapPushCampaigns(prefix, kind)`, or the `X-Push-Sender` header / `?sender=` query (`platform` or `tenant`), or
`null`. Pass the user id into `PushSender`: test sends to "me" go to that person's devices, and the campaign keeps who
created and scheduled it.

A tenant only ever sees and changes its own campaigns. Another sender's campaign answers 404.

## Test sends

- **To me:** `POST /campaigns/{id}/test` with no body sends to the signed-in person's own devices (as one of the app's
  users), in their language.
- **To chosen people:** `{ "recipientIds": ["1001", "1002"] }` sends to 1 to 20 people in the sender's audience.

Test sends are never recorded and never count toward the weekly cap. Quiet hours and opt-outs don't apply.
`{FirstName}` and other words get their fallback ("Hi there"). The push carries `test` = `"1"` and no open token,
so apps report nothing for it.

## Confirm before a large send

When you schedule a campaign that reaches more than `ConfirmAudienceAbove` people (default 1,000), the schedule route
answers **409** with `confirmationNeeded`, `people` and `devices`. Show the count, then send the same request again
with `"confirm": true`. Set `ConfirmAudienceAbove` to `0` to ask every time.

## "Use again" (copy)

`POST /campaigns/{id}/duplicate` makes a new draft from any campaign of yours, whatever its status: same texts,
pictures, links, audience, devices and festival. The name gets " (copy)" once (a copy of a copy doesn't add another).
Use it to send last month's offer again, or to fix a campaign that is already sending.

## Worked example: Example Shop's weekend offer

Example Shop wants to reach customers in Maharashtra (state code `27`) and Karnataka (`29`) on phones, on Saturday
16 January 2027 at 10:00 India time. You can do the same from C# with `IPushCampaignService`:

```csharp
var sender = PushSender.Platform(adminUserId);
var draft = await campaigns.CreateDraftAsync(
    sender,
    new CampaignDraft(
        Name: "Weekend offer",
        Contents:
        [
            new CampaignContent("en", "Hi {FirstName}, weekend offer!", "20% off all orders this Saturday and Sunday.", Link: "offers"),
            new CampaignContent("hi", "नमस्ते {FirstName}, वीकेंड ऑफ़र!", "इस शनिवार और रविवार सभी ऑर्डर पर 20% छूट।", Link: "offers"),
        ],
        Audience: [new AudienceCondition("state", ["27", "29"])],
        Devices: [PushDeviceKind.Android, PushDeviceKind.Ios]),
    cancellationToken);

var estimate = await campaigns.EstimateAsync(sender, draft.Audience, draft.Devices, cancellationToken);
await campaigns.TestSendAsync(sender, draft.Id, cancellationToken);
await campaigns.ScheduleAsync(sender, draft.Id, new DateTimeOffset(2027, 1, 16, 10, 0, 0, TimeSpan.FromHours(5.5)), cancellationToken);
```

This needs a `state` dimension in configuration (see [Audiences](Audiences)). The confirmation step belongs to the
HTTP route only; `ScheduleAsync` itself does not ask.

## Check it works

1. Start the app. It starts only if the configuration is valid; problems are listed at start-up.
2. `GET /api/push/config` as an admin returns your languages, links and limits.
3. Register a device with `PUT /api/push/devices` (see [Audiences](Audiences)).
4. Create a campaign, send a test to yourself, then schedule it with `"sendAtUtc": null`.
5. Within one dispatcher interval, `GET /api/push/campaigns/{id}/results` shows `"state": "done"` (or `"waiting"`
   if you are inside quiet hours). See [Delivery reports](Delivery-Reports).

The repository's [campaigns sample](https://github.com/hextasoft/Hexta.PushCampaigns/tree/main/samples/Hexta.PushCampaigns.Sample.Campaigns)
runs all of this on SQLite with seeded people and a provider that only logs.

## Common problems

| Message or symptom | Cause and fix |
|---|---|
| `MapPushCampaigns needs authorization: call services.AddAuthorization() (and the application's authentication).` | Add `AddAuthorization` (and your authentication) before mapping. |
| `MapPushCampaigns needs .AddCampaigns(...) and .AddCampaignEndpoints<TResolver>() on services.AddPushCampaigns().` | Register both. |
| Start-up fails with `Endpoints.OpenTokenKey must be a secret of at least 32 characters…` | Set the key (step 2). Outside Development it is always required. |
| 403 `You can't send campaigns.` | Your resolver returned `null`, or the user doesn't meet the sender's policy. |
| 403 `Platform campaigns are turned off.` | `Senders:Platform:Enabled` is false (same for Tenant). |
| 403 `You can't send tenant campaigns.` | The route asked for one kind and your resolver returned the other. |
| 500 on every editor route | The policy named in `Senders:…:Policy` is not defined in `AddAuthorization`. |
| 400 `The campaign needs text in the default language "en".` | Add a text in `DefaultLanguage`. |
| 400 `"fr" is not one of the configured languages (en, hi).` | Add the language to `Languages`, or remove that text. |
| 409 `A sent campaign can't be changed. Copy it instead.` | Use `duplicate`. |
| 409 `A scheduled campaign can't be deleted. Only drafts and cancelled campaigns can.` | Cancel it first. |
| 409 `The campaign sent to some people before it was cancelled, so it is kept for the weekly counts and results.` | It stays; copy it if you need it again. |
| 400 `A test send goes to 1 to 20 people.` | Send between 1 and 20 `recipientIds`. |
| Test send returns `You have no device registered for notifications.` | Register a device for the signed-in user first. |
| Nothing is ever sent | No dispatcher: add `AddCampaignDispatcherService()` or call `DispatchDueAsync` from your own job. |

## Next

- [Audiences](Audiences): the audience source, devices and opt-out.
- [Languages, time zones and quiet hours](Languages-Time-Zones-and-Quiet-Hours)
- [Delivery reports](Delivery-Reports)
- [Pictures](Pictures)
- [HTTP API](HTTP-API) and [Configuration reference](Configuration-Reference)
