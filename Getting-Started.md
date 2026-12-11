# Getting started

**What you'll do.** First you run the campaigns sample on your computer. It needs no keys and sends nothing for real,
so you can see campaigns, devices and delivery reports in 5 minutes. Then you write the smallest program that sends
one real push to one phone. Last, you set up the whole server API (campaigns, pictures and endpoints) in your own
ASP.NET Core app, step by step.

## Before you start

- The [.NET SDK](https://dotnet.microsoft.com/download). The repository pins **.NET SDK 11** in `global.json`, so you
  need it to run the samples from a clone. Your own app can target .NET 8, 10 or 11.
- Git.
- For the "send one push" part: a Firebase project and a test phone app (see [Firebase setup](Firebase-Setup)).

## Part A: run the campaigns sample (5 minutes)

The sample is `samples/Hexta.PushCampaigns.Sample.Campaigns`
([its README](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/samples/Hexta.PushCampaigns.Sample.Campaigns/README.md)).
It runs the campaign engine, the HTTP endpoints and the database (SQLite) with 21 made-up people. Its push provider
only **logs** what it would send.

1. Clone the repository.

   ```bash
   git clone https://github.com/hextasoft/Hexta.PushCampaigns.git
   cd Hexta.PushCampaigns
   ```

2. Trust the development certificate once, so browsers load the sample's pictures from `https://localhost:7180`.

   ```bash
   dotnet dev-certs https --trust
   ```

3. Start the sample.

   ```bash
   cd samples/Hexta.PushCampaigns.Sample.Campaigns
   dotnet run
   ```

   It listens on **http://localhost:5180** (and https://localhost:7180). It creates `sample.db` on the first run.

4. Ask for the editor's settings.

   ```bash
   curl http://localhost:5180/api/push/config
   ```

   You get JSON with the time zone, quiet hours, languages and more. There is no password: in this sample every
   request is the person `admin`. The sample refuses to start outside the Development environment.

5. Open http://localhost:5180/ in Chrome, Edge or Firefox, pick a person and press **Turn on notifications**. This
   browser now gets real Web Push notifications from the sample.

6. Try the campaign pages. Point the Angular or React demo at `http://localhost:5180/api/push` (see [Angular](Angular)
   and [React](React)), write a campaign and send it. The sample's sender runs every 10 seconds. Then open
   `GET /api/push/campaigns/{id}/results` to see the delivery report.

To start again, stop the sample and delete `sample.db`.

## Part B: send one push from your own program

This is the smallest useful program: a console app that sends one notification to one phone through Firebase.

1. Create the project and add the packages.

   ```bash
   dotnet new console -n SendOne
   cd SendOne
   dotnet add package Hexta.PushCampaigns.Firebase
   dotnet add package Microsoft.Extensions.Hosting
   ```

   `Hexta.PushCampaigns.Firebase` brings the core package `Hexta.PushCampaigns` with it.

2. Tell it where your Firebase service-account key is. Use an environment variable; never commit the key.

   ```bash
   # Linux and macOS
   export PushCampaigns__Firebase__CredentialFile=/secure/example-shop-firebase-key.json
   # Windows PowerShell
   $env:PushCampaigns__Firebase__CredentialFile = "C:\secure\example-shop-firebase-key.json"
   ```

3. Replace `Program.cs` with this.

   ```csharp
   using Hexta.PushCampaigns;
   using Microsoft.Extensions.DependencyInjection;
   using Microsoft.Extensions.Hosting;

   var builder = Host.CreateApplicationBuilder(args);

   builder.Services.AddPushCampaigns(builder.Configuration.GetSection(PushCampaignsOptions.SectionName))
       .AddFirebase(builder.Configuration.GetSection("PushCampaigns:Firebase"));

   using var host = builder.Build();
   await host.StartAsync(); // checks the settings now, with a clear message if one is wrong

   var push = host.Services.GetRequiredService<IPushNotificationService>();
   var deviceToken = args[0]; // the FCM registration token from your test app

   var result = await push.SendAsync(
       PushNotification.ToDevice(deviceToken, title: "Order ready", body: "Your order #1042 is packed"));

   Console.WriteLine(result); // for example "Firebase: 1 succeeded, 0 failed"
   if (!result.Succeeded)
   {
       Console.WriteLine(result.Error); // the category and a safe message
   }

   await host.StopAsync();
   ```

4. Run it with your test phone's token.

   ```bash
   dotnet run -- <device token>
   ```

The phone shows "Order ready". To learn more about notifications and results, read
[Sending notifications](Sending-Notifications).

## Part C: set up the API in your own ASP.NET Core app

These steps add campaigns, pictures and the HTTP endpoints to your app. Each step is short; the linked pages have the
details.

1. **Install the packages** ([Installation](Installation)).

   ```bash
   dotnet add package Hexta.PushCampaigns.Firebase                 # phones
   dotnet add package Hexta.PushCampaigns.WebPush                  # browsers
   dotnet add package Hexta.PushCampaigns.Campaigns
   dotnet add package Hexta.PushCampaigns.EntityFrameworkCore
   dotnet add package Hexta.PushCampaigns.AspNetCore
   dotnet add package Hexta.PushCampaigns.Images.SkiaSharp         # optional: resizes pictures
   ```

2. **Configure the provider.** Follow [Firebase setup](Firebase-Setup) and/or [Web Push setup](Web-Push-Setup). With
   both, name the default provider and send browsers to Web Push, in `appsettings.json`:

   ```json
   {
     "PushCampaigns": {
       "DefaultProvider": "Firebase",
       "WebPush": { "Subject": "mailto:support@example.com" },
       "Campaigns": {
         "Providers": { "Browser": "WebPush" },
         "Senders": { "Tenant": { "Enabled": false } }
       }
     }
   }
   ```

   Keys and secrets go in user secrets or environment variables, not in this file.

3. **Set the open-token key.** Every campaign push carries a signed token so the app can report "opened". Make a
   secret of at least 32 characters (for example `openssl rand -base64 48`) and keep it out of source control:

   ```bash
   dotnet user-secrets init        # once per project
   dotnet user-secrets set PushCampaigns:Campaigns:Endpoints:OpenTokenKey "<your secret>"
   ```

   In Development a missing key becomes a temporary one, with a warning. Anywhere else, start-up fails without it.
   Never change it once campaigns are out.

4. **Add the campaign tables to your DbContext**, then add a migration
   ([Campaigns](Campaigns)).

   ```csharp
   using Hexta.PushCampaigns.EntityFrameworkCore;

   public sealed class AppDbContext(DbContextOptions<AppDbContext> options) : DbContext(options)
   {
       protected override void OnModelCreating(ModelBuilder modelBuilder)
       {
           base.OnModelCreating(modelBuilder);
           modelBuilder.ApplyPushCampaigns();
       }
   }
   ```

   ```bash
   dotnet ef migrations add AddPushCampaigns
   dotnet ef database update
   ```

5. **Write your audience source**: a class that implements `IPushAudienceSource` and returns your users as
   `PushRecipient` (id, tenant, language, facts, time zone). This one returns a single made-up person; yours reads
   your users table. See [Audiences](Audiences).

   ```csharp
   using System.Runtime.CompilerServices;
   using Hexta.PushCampaigns.Campaigns;

   public sealed class ShopAudience(AppDbContext db) : IPushAudienceSource
   {
       public async IAsyncEnumerable<PushRecipient> GetRecipientsAsync(
           PushSender sender, [EnumeratorCancellation] CancellationToken cancellationToken)
       {
           await Task.Yield(); // read your users from db here
           yield return new PushRecipient(
               "u-1001",                                             // your user id
               null,                                                 // tenant id (null: your own users)
               "en",                                                 // language
               new Dictionary<string, string?> { ["firstName"] = "Asha" },
               "Asia/Kolkata");                                      // time zone
       }

       public Task<IReadOnlyList<PushOption>> GetOptionsAsync(
           string dimensionKey, PushSender sender, CancellationToken cancellationToken) =>
           Task.FromResult<IReadOnlyList<PushOption>>([]);
   }
   ```

6. **Write your caller resolver**: a class that implements `IPushCallerResolver`. It says whether the signed-in
   person may send campaigns (`GetSenderAsync`) and who they are as a recipient (`GetAudienceMemberAsync`). See
   [Audiences](Audiences).

   ```csharp
   using System.Security.Claims;
   using Hexta.PushCampaigns.AspNetCore;
   using Hexta.PushCampaigns.Campaigns;

   public sealed class ShopCallers : IPushCallerResolver
   {
       public ValueTask<PushSender?> GetSenderAsync(
           HttpContext context, PushSenderKind? requested, CancellationToken cancellationToken)
       {
           var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);
           PushSender? sender = userId is not null && context.User.IsInRole("admin")
               ? PushSender.Platform(userId)
               : null;
           return ValueTask.FromResult(sender);
       }

       public ValueTask<PushAudienceMember?> GetAudienceMemberAsync(
           HttpContext context, CancellationToken cancellationToken)
       {
           var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier);
           return ValueTask.FromResult(
               userId is null ? null : new PushAudienceMember(AudienceScope.Users, userId));
       }
   }
   ```

7. **Choose where pictures are kept** ([Pictures](Pictures)). For one server, a local folder served at an https
   address: `.AddLocalFolderImageStore(folder, publicBaseUrl)`. For S3, R2 or Azure Blob, your own store:
   `.AddImageStore<TStore>()`. To resize uploads to 1024 × 512 JPEG, add `.AddSkiaSharpImageProcessor()`.

8. **Register everything** in `Program.cs`.

   ```csharp
   using Hexta.PushCampaigns;
   using Hexta.PushCampaigns.Campaigns;
   using Hexta.PushCampaigns.Images.SkiaSharp;
   using Hexta.PushCampaigns.WebPush;

   var pictureFolder = Path.Combine(builder.Environment.ContentRootPath, "push-pictures");

   builder.Services.AddPushCampaigns(builder.Configuration.GetSection(PushCampaignsOptions.SectionName))
       .AddFirebase(builder.Configuration.GetSection("PushCampaigns:Firebase"))
       .AddWebPush(builder.Configuration.GetSection(WebPushProviderOptions.SectionName))
       .AddCampaigns(builder.Configuration.GetSection(CampaignOptions.SectionName))
       .AddAudienceSource<ShopAudience>()
       .AddEntityFrameworkStore<AppDbContext>()
       .AddLocalFolderImageStore(pictureFolder, new Uri("https://shop.example.com/push-pictures/"))
       .AddSkiaSharpImageProcessor()
       .AddCampaignEndpoints<ShopCallers>()
       .AddCampaignDispatcherService();
   ```

   `AddCampaignDispatcherService()` sends due campaigns in the background. The campaign editor's routes require the
   authorization policy named in `Senders:Platform:Policy` (default `"PlatformAdmin"`), so add that policy:

   ```csharp
   builder.Services.AddAuthorization(x => x.AddPolicy("PlatformAdmin", p => p.RequireRole("admin")));
   ```

9. **Map the endpoints** after authentication and authorization, and serve the picture folder.

   ```csharp
   using Microsoft.Extensions.FileProviders; // at the top of Program.cs

   Directory.CreateDirectory(pictureFolder);
   app.UseStaticFiles(new StaticFileOptions
   {
       FileProvider = new PhysicalFileProvider(pictureFolder),
       RequestPath = "/push-pictures",
   });
   app.UseAuthentication();
   app.UseAuthorization();

   app.MapPushCampaigns("/api/push");
   ```

## Check it works

1. Run your app. If a setting is wrong, start-up stops with a message that names it (for example
   `No Firebase credentials are configured. Set exactly one of PushCampaigns:Firebase:CredentialJson, ...`).
2. Signed in as an admin, call `GET /api/push/config`. You get the editor settings as JSON.
3. Register a device with `PUT /api/push/devices` (or let the [Flutter](Flutter) client or the
   [Core client](Core-Client) do it), then send a test with `POST /api/push/campaigns/{id}/test`.

## Common problems

| Message or symptom | What to do |
|---|---|
| `No push provider is registered. Add one after AddPushCampaigns(), for example .AddFirebase(...).` | Add `.AddFirebase(...)` or `.AddWebPush(...)`. |
| `More than one push provider is registered (...). Set PushCampaigns:DefaultProvider ...` | Set `PushCampaigns:DefaultProvider` (for example `"Firebase"`), and pass `GetSection("PushCampaigns")` to `AddPushCampaigns`. |
| `Endpoints.OpenTokenKey must be a secret of at least 32 characters ...` | Set `PushCampaigns:Campaigns:Endpoints:OpenTokenKey` (step 3). |
| The editor's routes answer 403 | Your `IPushCallerResolver.GetSenderAsync` returned null, or the person does not meet the sender's policy. |
| The sample's port is in use | Stop the other program, or change `applicationUrl` in the sample's `Properties/launchSettings.json`. |

## Next

- [Installation](Installation) — which packages for which need.
- [Firebase setup](Firebase-Setup) and [Web Push setup](Web-Push-Setup).
- [Campaigns](Campaigns) and [Pictures](Pictures).
