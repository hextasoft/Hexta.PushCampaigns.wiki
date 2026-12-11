# Sending notifications

**What you'll do.** You register the push service, build a `PushNotification` for one device, many devices or a
topic, send it, and read the result: which recipients got it, which failed, which tokens to delete and which to try
again later. At the end you see how to send to phones and browsers in one send.

## Before you start

- A provider package is installed and set up: [Firebase setup](Firebase-Setup) (phones) or
  [Web Push setup](Web-Push-Setup) (browsers).
- Device tokens. A phone app gets one from Firebase; a browser gives a subscription (see
  [Web Push setup](Web-Push-Setup)). You store them in your own table.

## Step 1: register the service

```csharp
builder.Services.AddPushCampaigns(builder.Configuration.GetSection(PushCampaignsOptions.SectionName))
    .AddFirebase(builder.Configuration.GetSection("PushCampaigns:Firebase"));
```

`AddPushCampaigns` registers `IPushNotificationService` as a singleton. It has three forms: no arguments (defaults),
an `IConfiguration` section (usually `"PushCampaigns"`), or an `Action<PushCampaignsOptions>`. Only the section form
reads `PushCampaigns:DefaultProvider`, `MaxConcurrency` and the other core settings from configuration.

## Step 2: build a notification

Pick a target with one of the four factory methods:

| Method | Sends to | Providers |
|---|---|---|
| `PushNotification.ToDevice(token, title, body)` | one device | Firebase, Web Push |
| `PushNotification.ToDevices(tokens, title, body)` | many devices (duplicates are sent once) | Firebase, Web Push |
| `PushNotification.ToTopic("offers", title, body)` | every device subscribed to a Firebase topic | Firebase only |
| `PushNotification.ToCondition("'offers' in topics && 'english' in topics", title)` | devices matching a topic expression | Firebase only |

Add the optional parts with a `with` expression:

```csharp
var notification = PushNotification.ToDevice(token, title: "Order ready", body: "Your order #1042 is packed") with
{
    ImageUrl = new Uri("https://cdn.example.com/orders/1042.jpg"), // absolute https
    Link = new Uri("exampleshop://orders/1042"),                   // https address or an app link
    Data = new Dictionary<string, string> { ["orderId"] = "1042" }, // string values only
    Priority = PushPriority.High,
    TimeToLive = TimeSpan.FromHours(4),
    CollapseKey = "order-1042",                                    // a newer one replaces an undelivered older one
    Android = new AndroidPushOptions { ChannelId = "orders" },
    Apple = new ApplePushOptions { Badge = 1 },
};
```

- **Data-only (silent) message:** no title, body or image, only `Data`. The app gets the data and shows nothing.
- **`Link`** goes to apps in the data key `link`, so don't put your own `link` key in `Data` as well.
- Platform settings: `AndroidPushOptions` (`ChannelId`, `Tag`, `Color` as `#rrggbb`, `Icon`, `ClickAction`),
  `ApplePushOptions` (`Badge`, `Category`, `ThreadId`, `ContentAvailable`, `MutableContent`) and `WebPushOptions`
  (`Icon`, `Badge`, `RequireInteraction`).

## Step 3: send it

```csharp
var result = await push.SendAsync(notification, cancellationToken);
```

`push` is the `IPushNotificationService` from dependency injection. To send many different notifications at once,
use `SendBatchAsync(list)`: it returns one `PushSendResult` per notification, in the same order. A batch may hold at
most `MaxNotificationsPerBatch` items (default 1,000); more throws `ArgumentException`.

A list of devices is split into chunks of `ChunkSize` tokens (default 250, never more than the provider allows:
500 for Firebase, 100 for Web Push) and sent `MaxConcurrency` calls at a time (default 2).

## Step 4: read the result

Problems come back **in the result**, not as exceptions. This is the pattern from the Firebase sample:

```csharp
if (result.Deliveries.Count == 0)
{
    // Rejected before sending: invalid, or the provider can't send to this kind of target.
    Console.WriteLine($"Not sent: {result.Error!.Category}: {result.Error.Message}");
    return;
}

foreach (var delivery in result.Deliveries)
{
    if (delivery.Succeeded)
    {
        continue;
    }

    if (delivery.ShouldRemoveToken)
    {
        // delete delivery.Recipient from your table
    }
    else if (delivery.Error!.IsRetryable)
    {
        // try again later, after delivery.Error.RetryAfter if it is set
    }
}
```

| Type | Useful members |
|---|---|
| `PushSendResult` | `Succeeded`, `IsPartialFailure`, `SucceededCount`, `FailedCount`, `Deliveries`, `Error`, `Provider` |
| `PushDelivery` (one per recipient) | `Recipient` (the token), `Succeeded`, `MessageId`, `Error`, `ShouldRemoveToken` |
| `PushError` | `Category`, `Message` (safe to log), `ProviderCode`, `IsRetryable`, `RetryAfter` |

`ToString()` on these types never prints tokens, text or data, so they are safe to log.

## Which tokens to delete

Delete a token **only** when `ShouldRemoveToken` is true. That is category `TokenNotRegistered`:

- Firebase: `Unregistered` (app uninstalled, token expired) or `SenderIdMismatch` (token from another Firebase project).
- Web Push: 404 or 410 (subscription gone), or 403 for one subscription (made with a different VAPID key; see
  [Web Push setup](Web-Push-Setup) for the guard when every browser is refused).

Keep the token for every other category. `InvalidToken` (empty, too long or with spaces) is not flagged, because it
usually means a bug in your code, not a dead device.

## Error categories

| Category | Meaning | Retried by the library? |
|---|---|---|
| `InvalidRequest` | The notification breaks a rule. Nothing was sent. | No |
| `NotSupported` | The provider can't send to this target (for example a topic through Web Push). | No |
| `AuthenticationFailed` / `AuthorizationFailed` | Wrong or missing credentials, or no permission. | No |
| `InvalidToken` | The token is empty or malformed. | No |
| `TokenNotRegistered` | The device is gone. Delete the token. | No |
| `RateLimited` | The service is throttling you. | Yes |
| `ProviderUnavailable` | The service is down or had an internal error. | Yes |
| `NetworkFailure` | The service could not be reached. | Yes |
| `Timeout` | No answer in time. The message may still have arrived. | Only if `Retry:RetryOnTimeout` is true |
| `ProviderRejected` | The service refused this message. Retrying unchanged won't help. | No |
| `Unknown` | Anything else. | No |

## Retries

The library retries temporary failures by itself, only for the recipients that failed:

- Up to `Retry:MaxRetries` extra tries (default 2, range 0–10; 0 turns retrying off).
- The wait doubles from `Retry:BaseDelay` (default 1 second), with random jitter, up to `Retry:MaxRetryDelay`
  (default 30 seconds).
- If the service asks to wait longer than `MaxRetryDelay` (Retry-After), the library does not wait. The delivery
  keeps `IsRetryable = true` and `RetryAfter`, so your own scheduler can try later. Firebase's quota error asks for
  60 seconds, so with default settings it comes back to you.
- Failures the Firebase SDK already retried itself are not retried again, so requests are never multiplied.
- Each provider call has its own time limit, `AttemptTimeout` (default 120 seconds).

Delivery is **at least once**: a timed-out request may still have been delivered. If you turn on `RetryOnTimeout`,
set a `CollapseKey` so a repeat replaces the first. Background: ADR
[0004](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/docs/adr/0004-resilience.md) and
[0010](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/docs/adr/0010-resilience-review.md).

## Phones and browsers in one send (several providers)

1. Register both providers and set the default provider. Topics, conditions and tokens that name no provider go to it.

   ```json
   { "PushCampaigns": { "DefaultProvider": "Firebase" } }
   ```

   ```csharp
   builder.Services.AddPushCampaigns(builder.Configuration.GetSection("PushCampaigns"))
       .AddFirebase(builder.Configuration.GetSection("PushCampaigns:Firebase"))
       .AddWebPush(builder.Configuration.GetSection("PushCampaigns:WebPush"));
   ```

2. Name the provider for each token. Provider names are `"Firebase"` and `"WebPush"` (case does not matter).

   ```csharp
   var devices = new[]
   {
       new DeviceToken(phoneToken, "Firebase"),
       new DeviceToken(browserToken, "WebPush"),
   };
   var result = await push.SendAsync(
       new PushNotification(PushTarget.RoutedDevices(devices)) { Title = "Order ready", Body = "Your order #1042 is packed" },
       cancellationToken);
   ```

The result lists deliveries in your input order, and `result.Provider` is `"Firebase, WebPush"`. A provider's own
rules (for example "browsers open https links only") fail only that provider's recipients. A token that names an
unknown provider fails with `NotSupported`; the others are still sent. For one device, use
`PushTarget.Device(token, "WebPush")`. Background: [ADR 0015](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/docs/adr/0015-several-providers-and-routing.md).

## Your own rules

Add a validation rule that runs before every send:

```csharp
public sealed class ShortTitles : IPushNotificationValidator
{
    public PushError? Validate(PushNotification notification) =>
        notification.Title is { Length: > 65 }
            ? new PushError(PushErrorCategory.InvalidRequest, "Keep titles to 65 characters.")
            : null;
}

builder.Services.AddPushCampaigns(...).AddFirebase(...).AddValidator<ShortTitles>();
```

## Check it works

Send to one test device and print the result. `Console.WriteLine(result)` prints for example
`Firebase: 1 succeeded, 0 failed`, or `Rejected by Firebase: InvalidRequest` when a rule failed.

## Common problems

| `Error.Message` | What to do |
|---|---|
| `The notification has no title, body, image or data.` | Set at least one of them. |
| `The image URL must be an absolute https address.` | Use `https://…` for `ImageUrl` (also for `Web.Icon` and `Web.Badge`). |
| `The link must be an absolute https address or an app link (not javascript, data or file).` | Fix `Link`. Plain `http` is allowed only for this computer (`localhost`). |
| `The data key "link" is reserved when Link is set. ...` | Remove `link` from `Data`, or leave `Link` empty. |
| `The Android colour must be in the form #rrggbb.` | For example `#1a73e8`. |
| `The device list has more than 10000 tokens (MaxDevicesPerSend).` | Split the list, or raise `MaxDevicesPerSend`. |
| `The WebPush provider cannot send to a topic target.` | Topics and conditions are Firebase only. |
| `The message is larger than Firebase allows (4096 bytes for title, body, image and data).` | Make the data smaller (2,048 bytes for topics and conditions). |
| `Firebase reserves the data keys "from", "message_type" and keys starting with "google." or "gcm.".` | Rename the key. |

## Next

- [Firebase setup](Firebase-Setup) and [Web Push setup](Web-Push-Setup).
- [Campaigns](Campaigns) — let the library choose recipients, schedule and report for you.
- [Configuration reference](Configuration-Reference) — every setting.
