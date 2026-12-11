# Going to Production

**What you'll do:** walk through every setting and service your application needs before it sends campaigns to real
phones and browsers. You will move the three secrets out of your code, create the database tables, set up picture
storage, check https, decide where the background sender runs, review the limits and logging, and finish by sending
yourself a real test campaign.

The package keeps no files of its own and runs no web server of its own. Everything below lives in your application.

## Before you start

- Campaigns work on your machine (see [Getting Started](Getting-Started)).
- You have a production Firebase project for phones ([Firebase Setup](Firebase-Setup)) and/or a Web Push key pair for
  browsers ([Web Push Setup](Web-Push-Setup)).
- You know where your production secrets live: a secret store (Azure Key Vault, AWS Secrets Manager, Kubernetes
  secrets, ...) or environment variables on the server.

## The checklist

Copy this list into your release ticket and tick each line.

- [ ] 1. `OpenTokenKey` set from a secret store or environment variable (32+ characters)
- [ ] 2. Firebase key set from a secret store or environment variable
- [ ] 3. VAPID private key set from a secret store or environment variable
- [ ] 4. One set of secrets per environment, and `OpenTokenKey` and the VAPID keys never changed afterwards
- [ ] 5. Database tables created with a migration
- [ ] 6. Picture storage set up, reachable over https, allowed through the firewall / CDN / WAF
- [ ] 7. The API served over https
- [ ] 8. The background sender running (one or more servers)
- [ ] 9. Forwarded headers set up if you are behind a proxy or load balancer
- [ ] 10. Limits reviewed (receipts per minute, weekly cap, confirmation threshold)
- [ ] 11. Logging and monitoring on
- [ ] 12. Test campaign with a picture received on Android, iPhone and a browser

## 1. The open-token key

Every campaign push carries a signed token, so the app can report "opened" and "delivered" without signing in. The
server signs it with `PushCampaigns:Campaigns:Endpoints:OpenTokenKey` (HMAC-SHA256).

1. Make a random secret of at least 32 characters:

   ```bash
   openssl rand -base64 48
   ```

2. Store it in your secret store, or as this environment variable (double underscores stand for `:`):

   ```bash
   PushCampaigns__Campaigns__Endpoints__OpenTokenKey=<the secret>
   ```

3. Never put it in a committed `appsettings.json`.

Without a key of 32+ characters, start-up stops in every environment except **Development** with:

```text
Endpoints.OpenTokenKey must be a secret of at least 32 characters (from a secret store or an environment variable). Only in the Development environment, with the endpoints package, does a missing key become a temporary one.
```

In Development, `AddCampaignEndpoints` or `AddCampaignDispatcherService` makes a temporary key for the process and logs
a warning. Opens of pushes sent before a restart can't be reported then, so never rely on that on a real server.

## 2. The Firebase key (phones)

Firebase needs exactly one credential source. For a service-account key from a secret store or environment variable,
use `CredentialJson`. It accepts the key's JSON or base64 of it (handy in environment variables):

```bash
PushCampaigns__Firebase__CredentialJson=<the key JSON, or base64 of it>
```

The other choices are `PushCampaigns:Firebase:CredentialFile` (a path to the key file) and
`PushCampaigns:Firebase:UseApplicationDefaultCredentials` (`true`: `GOOGLE_APPLICATION_CREDENTIALS`, workload identity
on Google Cloud). Set only one; start-up fails with `More than one Firebase credential source is set (...)` otherwise.

Make sure `DryRun` is **not** `true` in production: with it, Firebase checks every message but no device receives
anything.

## 3. The VAPID keys (browsers)

1. Generate one pair per environment, once: `VapidKeyPair.Generate()` in code, or `dotnet run -- generate-keys` in the
   Web Push sample.
2. Put the private key in your secret store or this environment variable:

   ```bash
   PushCampaigns__WebPush__PrivateKey=<private key>
   PushCampaigns__WebPush__PublicKey=<public key>
   PushCampaigns__WebPush__Subject=mailto:support@example.com
   ```

3. Give the public key to your web app too. Browsers subscribe with it (`applicationServerKey`). It is not a secret.

## 4. One set per environment, never changed

Use different secrets for development, staging and production, and keep each one for the life of that environment.

| Secret | What happens if you change it |
|---|---|
| `OpenTokenKey` | Tokens in pushes already sent stop working: their opens and deliveries can't be counted (they get HTTP 400) |
| VAPID key pair | Every browser subscription stops working. Each browser must subscribe again with the new public key |
| Firebase key | A new key for the **same** project is fine. A different Firebase project makes every phone token fail (`SenderIdMismatch`), so they are marked as gone |

## 5. Database tables

With `Hexta.PushCampaigns.EntityFrameworkCore`, the tables live in your own database through your own DbContext.

1. Call `modelBuilder.ApplyPushCampaigns()` in your context's `OnModelCreating`. It adds `PushCampaigns`,
   `PushResults`, `PushEvents`, `PushDevices` and `PushPreferences` in the schema `push` (names come from
   `Storage:Schema` and `Storage:TablePrefix`).
2. Add a migration in your project, as for any other model change:

   ```bash
   dotnet ef migrations add PushCampaigns
   ```

3. Apply it the way you apply your other migrations (a deploy step, `dotnet ef database update`, or a migration
   bundle).
4. After each package upgrade, run `dotnet ef migrations add` again to see whether the model changed.

`EnsureCreated` (as in the sample) is for samples only.

## 6. Picture storage and firewall

Only if campaigns have pictures. Follow [Pictures](Pictures), then check:

- [ ] The store is registered (`AddLocalFolderImageStore` or `AddImageStore<T>`).
- [ ] With several servers, the store is object storage or a shared disk, not one server's folder.
- [ ] On Linux with SkiaSharp, `SkiaSharp.NativeAssets.Linux.NoDependencies` is referenced.
- [ ] A picture address opens in a private browser window.
- [ ] A made-up address in the picture folder gives **404**, not **403** (403 means a firewall or WAF still blocks it).
- [ ] With Cloudflare R2 and a custom domain, a WAF rule blocks everything except the picture folder.

## 7. https

- Serve the API over https. Apps and service workers post receipts to it, and browsers require https for Web Push.
- Picture addresses must be https. The server refuses anything else.
- `LinkBaseUrl` (if set) must be an absolute https address without a query, such as `https://app.example.com`.

## 8. The background sender

`AddCampaignDispatcherService()` starts a background service that, every `Dispatcher:IntervalSeconds` (default 60),
sends due campaigns and once a day archives old results. Without it, scheduled campaigns never go out unless you call
`IPushCampaignDispatcher.DispatchDueAsync()` from your own job runner.

**Several servers at once are safe.** This is what the code does:

1. Each run reads the due campaigns, then tries to **lease** each one. The lease is a single conditional database
   update: only the run whose update changes the row gets the campaign. The others skip it.
2. The run sends in chunks of `SendChunkSize` people (default 1,000). After each chunk it records the results and
   renews its lease for `Dispatcher:LeaseSeconds` (default 600).
3. If a server stops half-way (restart, crash), the lease runs out and another run takes the campaign over. It sends
   only to people with no recorded result. Only the chunk that was in flight when the server stopped can be sent twice.
4. If someone cancels a sending campaign, the next lease renewal fails and the run stops after its current chunk.

So you can run the service on every server, or on one worker only. Both are correct. A custom store must make its
status and lease methods atomic in the same way.

## 9. Behind a proxy or load balancer

`POST /opened` and `POST /delivered` need no sign-in, so they are limited per network address
(`Endpoints:ReceiptsPerMinute`, default 300; more get HTTP 429). The address is `HttpContext.Connection.RemoteIpAddress`.

Behind a reverse proxy, every request comes from the proxy's address unless you set up forwarded headers. Then all
your users share one limit of 300 a minute, and receipts after that are lost. Add ASP.NET Core's forwarded headers:

```csharp
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
});

var app = builder.Build();
app.UseForwardedHeaders();
```

Configure `KnownProxies` / `KnownNetworks` for your proxy as the ASP.NET Core documentation describes. The count is
kept in each server's memory, so with several servers each one counts on its own.

## 10. Limits

| Setting | Default | Range | Meaning |
|---|---|---|---|
| `Campaigns:Endpoints:ReceiptsPerMinute` | 300 | 10 – 100,000 | Open and delivery reports per address per minute |
| `Campaigns:Endpoints:OpenTokenDays` | 30 | 1 – 365 | How long an open token is accepted after sending |
| `Campaigns:WeeklyCap` | 2 | 1 – 50 | Most campaign pushes one person gets in 7 days |
| `Campaigns:Senders:Tenant:WeeklyCapPerTenant` | 3 | 1 – 50 or empty | Most from one tenant in 7 days |
| `Campaigns:ConfirmAudienceAbove` | 1,000 | 0 – 10,000,000 | Scheduling for more people needs `"confirm": true` |
| `Campaigns:SendChunkSize` | 1,000 | 1 – 10,000 | People per chunk while sending |
| `Campaigns:Dispatcher:IntervalSeconds` | 60 | 5 – 3,600 | Time between sender runs |
| `Campaigns:Dispatcher:LeaseSeconds` | 600 | 60 – 7,200 | How long a stopped run holds a campaign |
| `Campaigns:Retention:ResultsDays` | 90 | 7 – 3,650 | Per-person results kept; then totals only |
| `MaxConcurrency` | 2 | 1 – 64 | Provider calls at once within one send |
| `WebPush:MaxConcurrentRequests` | 10 | 1 – 64 | Browser requests at once in one provider call |

All keys start with `PushCampaigns:`. Values outside their range stop start-up with a message naming the setting.

## 11. Logging

The package logs counts and ids only, never tokens, text or recipient ids. Make sure these categories reach your logs:

```json
{
  "Logging": {
    "LogLevel": {
      "Hexta.PushCampaigns": "Information"
    }
  }
}
```

Messages worth an alert:

| Level | Message starts with | Meaning |
|---|---|---|
| Error | `Campaign dispatcher run failed` | A sender run threw; the next run tries again |
| Warning | `Campaign ... resumed after its dispatcher stopped` | A server stopped while sending |
| Warning | `Web Push: ... refused the VAPID authorization` | Check the VAPID keys and subject |
| Error | `Firebase app could not be created` | Check the Firebase credential |
| Warning | `Push ... had failures` | Some recipients failed, with the error categories |

For tracing and metrics, listen to the `ActivitySource` and `Meter` named `Hexta.PushCampaigns` (counters
`hexta.push.deliveries` and `hexta.push.retries`, histogram `hexta.push.send.duration`).

## 12. Send yourself a test campaign

1. Sign in to your app on an **Android phone**, an **iPhone** and a **browser** with the same account, and allow
   notifications on each.
2. Create a campaign with a title, text, a picture and a link.
3. Send a test to yourself (`POST /campaigns/{id}/test` with no body). The answer `{ devices, sent, failed, error }`
   should show 3 devices and 3 sent.
4. Check on each device: the notification arrives, the picture shows, and a tap opens the right page.
5. Schedule a real campaign to a small audience (for example yourself and a colleague) and open the delivery report a
   few minutes later. You should see **sent**, then **delivered** and **opened** once you tap it.

Test sends never count towards the weekly cap, carry no open token (so they are never counted as opened), and ignore
quiet hours.

## Common problems

- **Start-up fails right after deploy.** Read the exception: it lists every invalid setting. The usual one is the
  missing `OpenTokenKey` (see [Troubleshooting-and-FAQ](Troubleshooting-and-FAQ)).
- **Scheduled campaigns never go out.** `AddCampaignDispatcherService()` is missing, or the host stops idle processes
  (some app hosts stop the app when no request comes in). Keep the app running or call the dispatcher from a job.
- **Opens are far below what you expect.** Check section 9 (proxy) and that `OpenTokenKey` did not change.
- **Pictures missing on phones.** See [Pictures](Pictures), "Common problems".

## Next

- [Configuration-Reference](Configuration-Reference): every setting.
- [Delivery-Reports](Delivery-Reports): reading the numbers after your first campaign.
- [Troubleshooting-and-FAQ](Troubleshooting-and-FAQ)
