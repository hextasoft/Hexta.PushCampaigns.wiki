# Configuration reference

## What you'll do

You will look up any setting: its configuration key, type, default, the values it accepts and what it does. Every
value here was read from the options classes and their start-up checks. Every setting has a default; a missing
setting means "the default". A value out of range stops the app at start-up with a message that names it.

## Before you start

- Settings are bound from `appsettings.json`, environment variables or any other ASP.NET Core configuration source.
- In environment variables, replace `:` with `__`, for example `PushCampaigns__Campaigns__WeeklyCap=3`.
- Time spans are written `hh:mm:ss` (for example `00:02:00` for two minutes).
- **Secrets** are marked **(secret)** below. Put them in a secret store or environment variables, never in a committed file.

## Steps

1. Find the section for what you want to change: [core sending](#pushcampaigns-core-sending),
   [Firebase](#pushcampaignsfirebase), [Web Push](#pushcampaignswebpush) or
   [campaigns](#pushcampaignscampaigns).
2. Copy the key into your configuration with your value.
3. Start the app. If a value is wrong, start-up fails and lists every problem.

## `PushCampaigns` (core sending)

Bound by `services.AddPushCampaigns(configuration.GetSection("PushCampaigns"))`.

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `DefaultProvider` | string | none | A registered provider's name (`Firebase`, `WebPush`), ignoring case | Where devices that name no provider go. Required when more than one provider is registered. |
| `MaxConcurrency` | int | `2` | 1–64 | Provider calls at once within one send. |
| `ChunkSize` | int | `250` | 1–10,000 | Device tokens per provider call (capped at the provider's own maximum). |
| `MaxDevicesPerSend` | int | `10000` | 1–1,000,000 | Most tokens in one many-devices notification. |
| `MaxNotificationsPerBatch` | int | `1000` | 1–100,000 | Most notifications in one batch send. Campaigns send in batches no larger. |
| `AttemptTimeout` | time span | `00:02:00` | 100 ms – 10 min | Time limit for one provider call. |
| `Retry:MaxRetries` | int | `2` | 0–10 | Retries after the first attempt for temporary failures. 0 turns retrying off. |
| `Retry:BaseDelay` | time span | `00:00:01` | 0 – 10 min, not more than `MaxRetryDelay` | First wait; doubles each retry, with jitter. |
| `Retry:MaxRetryDelay` | time span | `00:00:30` | 0 – 10 min | Longest wait before a retry. |
| `Retry:RetryOnTimeout` | bool | `false` | | Retry attempts that timed out (the message may already have arrived). |

## `PushCampaigns:Firebase`

Bound by `.AddFirebase(configuration.GetSection("PushCampaigns:Firebase"))`. Set exactly one credential source. See
[Firebase setup](Firebase-Setup).

| Key | Type | Default | What it does |
|---|---|---|---|
| `ProjectId` | string | none | The Firebase project id. Optional when the credential contains it. |
| `CredentialJson` **(secret)** | string | none | A service-account key as JSON, or base64 of the JSON. |
| `CredentialFile` | string | none | Path of a service-account key file (the file is a secret). |
| `UseApplicationDefaultCredentials` | bool | `false` | Use Google Application Default Credentials. |
| `DryRun` | bool | `false` | Firebase checks messages but delivers nothing. For tests and staging. |

## `PushCampaigns:WebPush`

Bound by `.AddWebPush(configuration.GetSection("PushCampaigns:WebPush"))`. See [Web Push setup](Web-Push-Setup).

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `Subject` | string | none (required) | `mailto:` address or `https:` URL | Who push services can contact about you. |
| `PublicKey` | string | none (required) | VAPID public key | Also given to browsers when they subscribe. Not secret. |
| `PrivateKey` **(secret)** | string | none (required) | VAPID private key | Signs every request. Keep it the same, or every browser must subscribe again. |
| `DefaultTimeToLive` | time span | 28 days | 0 – 28 days | How long a push service keeps a message for an offline browser. |
| `DefaultUrgency` | string | none | `VeryLow`, `Low`, `Normal`, `High` | Urgency when a notification sets no priority. |
| `DefaultTopic` | string | none | 1–32 of letters, digits, `-`, `_` | Topic header when a notification has no collapse key. |
| `AllowedEndpointHosts` | list of strings | known push services | Host names only | Push service hosts the server may call. |
| `MaxConcurrentRequests` | int | `10` | 1–64 | HTTP requests at once per provider call. |

## `PushCampaigns:Campaigns`

Bound by `.AddCampaigns(configuration.GetSection("PushCampaigns:Campaigns"))`.

### General

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `TimeZone` | string | `Asia/Kolkata` | An IANA or Windows id the server knows | Clock for people with no known time zone; days in reports. |
| `QuietHours:From` | string | `21:00` | `HH:mm`; both or neither; not equal to `To` | Start of the window when campaigns wait, on each person's clock. |
| `QuietHours:To` | string | `09:00` | `HH:mm` | End of the window. May be earlier than `From` (crosses midnight). Both empty = no quiet hours. |
| `WeeklyCap` | int | `2` | 1–50 | Most campaign pushes one person gets in 7 days, counted per audience kind (app users and businesses' customers apart). |
| `DefaultLanguage` | string | `en` | One of `Languages` | Every campaign needs text in it; the fallback language. |
| `SendChunkSize` | int | `1000` | 1–10,000 | People per chunk when sending. Results are saved and the lease renewed after each chunk. If the server stops mid-chunk, that chunk may be sent again. |
| `ConfirmAudienceAbove` | int | `1000` | 0–10,000,000 | Scheduling through the HTTP route for more people than this needs `"confirm": true`. `0` asks every time. |
| `LinkBaseUrl` | string | none | Absolute `https` address, no query or fragment | Browser pushes get `url` = this + the link's path. Without it, the path alone. |
| `Providers` | map of device kind → provider name | none | Keys `Android`, `Ios`, `Browser`; value not empty | The provider each device kind goes through, for example `{ "Browser": "WebPush" }`. Kinds not listed go to the default provider. |

### `Languages` (list)

Default: English (`en`) only.

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `Code` | string | required | BCP 47 tag (`en`, `hi`, `zh-Hans`, `pt-BR`, `es-419`), unique | The language. |
| `Name` | string | required | | Shown in the editor, written in the language itself. |
| `Direction` | string | worked out from `Code` | `Ltr`, `Rtl` | Text direction for the editor. |

### `Text`

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `TitleMax` | int | `65` | 10–200 | Longest title, in characters as people see them. |
| `BodyMax` | int | `240` | 20–1,000 | Longest body. |

### `Image`

Checked when pictures are uploaded with `POST /images`. See [Pictures](Pictures).

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `MaxBytes` | long | `1048576` (1 MiB) | 1 KiB – 5 MiB | Largest stored picture. |
| `MaxUploadBytes` | long | `10485760` (10 MiB) | 1 KiB – 25 MiB | Largest upload when an image processor is registered (it shrinks to `MaxBytes`). Without one, `MaxBytes` applies. |
| `AspectRatio` | string | `2:1` | `W:H`, each 1–999 | Shape the editor asks for. |
| `EnforceAspectRatio` | bool | `false` | | `true` refuses other shapes (5% tolerance); `false` accepts with a warning. |
| `MinWidth` | int | `300` | 1–4,096, not more than `MaxWidth` | Narrowest picture without a processor. |
| `MaxWidth` | int | `2048` | 100–8,192 | Widest picture without a processor. |
| `MaxHeight` | int | `2048` | 100–8,192 | Tallest picture without a processor. |
| `TargetWidth` | int | `1024` | 100–4,096 | Width an image processor makes every upload. |
| `TargetHeight` | int | `512` | 50–4,096 | Height an image processor makes every upload. |
| `JpegQuality` | int | `82` | 30–100 | JPEG quality a processor starts at, stepping down by 5. |
| `MinJpegQuality` | int | `60` | 10 – `JpegQuality` | Lowest JPEG quality a processor goes to. |

### `Channel`

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `AndroidChannelId` | string | `offers` | Not empty | Android notification channel id, sent in the push's `channel` key. |
| `AndroidChannelName` | string | `Offers and tips` | Not empty | Channel name people see in Android settings. |

### `Senders:Platform` and `Senders:Tenant`

At least one must be enabled.

| Key | Type | Default (Platform / Tenant) | Valid | What it does |
|---|---|---|---|---|
| `Enabled` | bool | `true` / `true` | | Whether this kind of sender can send. A scheduled campaign of a sender turned off is cancelled when due. |
| `Policy` | string | `PlatformAdmin` / `TenantAdmin` | Not empty when enabled | The authorization policy the editor routes require. Define it with `AddAuthorization`. |
| `Devices` | list | empty = `Android, Ios, Browser` / `Browser` | `Android`, `Ios`, `Browser` | Device kinds this sender reaches. |
| `WeeklyCapPerTenant` | int | none / `3` | 1–50, or left out | Most pushes one customer gets from one business in 7 days, on top of `WeeklyCap`. Used for tenant senders. |
| `RequireOptIn` | bool | `false` / `true` | | `true`: only people who said yes get campaigns. `false`: everyone except those who said no. |

Note: setting `Devices` or other keys of a sender in configuration keeps the other defaults of that sender.

### `Dimensions` (list)

Audience choices in the editor, in order. Default none (everyone). See [Audiences](Audiences).

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `Key` | string | required | Unique | The fact key in `PushRecipient.Facts`. |
| `Label` | string | required | | Shown in the editor. |
| `Type` | string | `MultiSelect` | `MultiSelect`, `Choice`, `DaysAgo`, `Language`, `Device` | How it is asked for and matched. One `Language` and one `Device` at most. |
| `Options` | list or string | none | A list of values, `"IndianStates"` or `"FromProduct"`; only for `MultiSelect` and `Choice`, which need one | The values to pick from. |
| `Senders` | list | empty = both | `Platform`, `Tenant` | Which senders may use it. |

### `Links` (list)

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `Key` | string | required | 1–64 of letters, digits, `-`, `_`, `.`; unique | What a campaign stores and the push carries in `link`. |
| `Label` | string | required | | Shown in the editor's picker. |
| `Path` | string | required | Starts with `/` | The page in your app. |

### `Personalisation` (list)

Default: one word, `FirstName` from the fact `firstName`, fallback `there`. A list you set replaces it.

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `Token` | string | `FirstName` | A letter then up to 39 letters or digits; unique | Written `{Token}` in text. |
| `Fact` | string | `firstName` | Not empty | The fact it is filled from. |
| `Fallback` | string | `there` | May be empty, not null | Used when the person has no value. |
| `Fallbacks` | map of language → string | none | Keys are BCP 47 tags | A fallback per language. |

### `FestivalCalendar`

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `Enabled` | bool | `true` | | Whether the editor shows festival suggestions. |
| `Source` | string | `BuiltInIndia` | `BuiltInIndia` | The built-in calendar is India's. |

### `Retention`

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `ResultsDays` | int | `90` | 7–3,650 | Days per-person results and events are kept after a campaign is sent; then only totals. |

### `Storage`

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `Schema` | string | `push` | Letters, digits, `_`; not starting with a digit | Database schema for the tables. |
| `TablePrefix` | string | `Push` | The same | Prefix of every table name. |

These are checked at start-up, but `modelBuilder.ApplyPushCampaigns()` does not read configuration: pass the same
names to `ApplyPushCampaigns(new StorageOptions { … })` in your `DbContext`.

### `Endpoints`

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `OpenTokenKey` **(secret)** | string | none (required) | At least 32 characters | Signs the open token in every campaign push. Never logged. Same on every server; never change it once campaigns are out. Only in Development, with the endpoints package, a missing key becomes a temporary one with a warning. |
| `OpenTokenDays` | int | `30` | 1–365 | Days after sending an open token is accepted. |
| `DevicePolicy` | string | none | A policy name | Policy for the device, preference and action routes. Empty = any signed-in user. |
| `ReceiptsPerMinute` | int | `300` | 10–100,000 | Open and delivery reports per minute from one network address; more get 429. |

### `Dispatcher`

| Key | Type | Default | Valid | What it does |
|---|---|---|---|---|
| `IntervalSeconds` | int | `60` | 5–3,600 | Seconds between runs of the background sender. |
| `LeaseSeconds` | int | `600` | 60–7,200 | How long a run holds a campaign it is sending (renewed after every chunk). If a server stops, another resumes the campaign after this time. |

## A complete `appsettings.json`

Secrets are left out on purpose; set them as environment variables (shown after).

```json
{
  "PushCampaigns": {
    "DefaultProvider": "Firebase",
    "MaxConcurrency": 2,
    "ChunkSize": 250,
    "AttemptTimeout": "00:02:00",
    "Retry": { "MaxRetries": 2, "BaseDelay": "00:00:01", "MaxRetryDelay": "00:00:30", "RetryOnTimeout": false },

    "Firebase": { "ProjectId": "example-shop" },

    "WebPush": {
      "Subject": "mailto:support@example.com",
      "PublicKey": "<VAPID public key>"
    },

    "Campaigns": {
      "TimeZone": "Asia/Kolkata",
      "QuietHours": { "From": "21:00", "To": "09:00" },
      "WeeklyCap": 2,
      "DefaultLanguage": "en",
      "Languages": [
        { "Code": "en", "Name": "English" },
        { "Code": "hi", "Name": "हिन्दी" },
        { "Code": "ar", "Name": "العربية" }
      ],
      "Text": { "TitleMax": 65, "BodyMax": 240 },
      "Image": { "MaxBytes": 1048576, "AspectRatio": "2:1", "EnforceAspectRatio": false, "MaxUploadBytes": 10485760 },
      "Channel": { "AndroidChannelId": "offers", "AndroidChannelName": "Offers and tips" },
      "Senders": {
        "Platform": { "Enabled": true, "Policy": "PlatformAdmin", "Devices": [ "Android", "Ios", "Browser" ] },
        "Tenant": { "Enabled": true, "Policy": "TenantAdmin", "Devices": [ "Browser" ], "WeeklyCapPerTenant": 3, "RequireOptIn": true }
      },
      "Dimensions": [
        { "Key": "state", "Label": "States", "Type": "MultiSelect", "Options": "IndianStates", "Senders": [ "Platform" ] },
        { "Key": "plan", "Label": "Plan", "Type": "MultiSelect", "Options": "FromProduct", "Senders": [ "Platform" ] },
        { "Key": "customerType", "Label": "Customer type", "Type": "Choice", "Options": [ "new", "regular" ] },
        { "Key": "lastActive", "Label": "Last active", "Type": "DaysAgo" },
        { "Key": "language", "Label": "Language", "Type": "Language" },
        { "Key": "device", "Label": "Device", "Type": "Device" }
      ],
      "Links": [
        { "Key": "offers", "Label": "Offers page", "Path": "/offers" },
        { "Key": "orders", "Label": "My orders", "Path": "/orders" }
      ],
      "LinkBaseUrl": "https://app.example.com",
      "Personalisation": [
        { "Token": "FirstName", "Fact": "firstName", "Fallback": "there", "Fallbacks": { "hi": "दोस्त" } }
      ],
      "FestivalCalendar": { "Enabled": true, "Source": "BuiltInIndia" },
      "Retention": { "ResultsDays": 90 },
      "Storage": { "Schema": "push", "TablePrefix": "Push" },
      "SendChunkSize": 1000,
      "ConfirmAudienceAbove": 1000,
      "Endpoints": { "OpenTokenDays": 30, "DevicePolicy": null, "ReceiptsPerMinute": 300 },
      "Dispatcher": { "IntervalSeconds": 60, "LeaseSeconds": 600 },
      "Providers": { "Browser": "WebPush" }
    }
  }
}
```

Secrets, as environment variables:

```bash
export PushCampaigns__Campaigns__Endpoints__OpenTokenKey="<at least 32 characters, for example from: openssl rand -base64 48>"
export PushCampaigns__WebPush__PrivateKey="<VAPID private key>"
export PushCampaigns__Firebase__CredentialJson="<service-account JSON or its base64>"
```

## Check it works

1. Start the app. Wrong values stop it with messages such as `WeeklyCap must be between 1 and 50 (was 0).`
2. `GET /api/push/config` as an admin shows the campaign values the editor uses.

## Common problems

| Message | Cause and fix |
|---|---|
| `No push provider is registered. Add one after AddPushCampaigns(), for example .AddFirebase(...).` | Add a provider. |
| `More than one push provider is registered (…). Set PushCampaigns:DefaultProvider …` | Set `DefaultProvider`. |
| `PushCampaigns:DefaultProvider is "…", but no registered push provider has that name (registered: …).` | Fix the name. |
| `Endpoints.OpenTokenKey must be a secret of at least 32 characters …` | Set the key. |
| `At least one of Senders.Platform and Senders.Tenant must be enabled.` | Turn one on. |
| `Senders.Tenant.Policy must name an authorization policy.` | Give the policy name. |
| `Dimension "plan" has both a list of Options and a named source; use one.` | Pick one. |
| `Dimension "plan" names an unknown option source "Product" (use "IndianStates" or "FromProduct").` | Fix the name. |
| `Link key "my offers" must be letters, digits, '-', '_' or '.' (at most 64), so it can't be mistaken for an address.` | Use `my-offers`. |
| `Every link needs a Key, a Label and a Path starting with "/".` | Fix the link. |
| `LinkBaseUrl "http://…" must be an absolute https address without a query, such as "https://app.example.com".` | Use https. |
| `Image.AspectRatio "2x1" must look like "2:1".` | Use a colon. |
| `Storage.Schema and Storage.TablePrefix must be plain identifiers (letters, digits and _, not starting with a digit).` | Fix the names. |
| `Providers.Browser must name a push provider, for example "WebPush".` | Give a provider name. |
| `FestivalCalendar.Source "…" is not known (use "BuiltInIndia").` | Use `BuiltInIndia`, or set `Enabled` to false. |

## Next

- [Campaigns](Campaigns)
- [Languages, time zones and quiet hours](Languages-Time-Zones-and-Quiet-Hours)
- [Going to production](Going-to-Production)
