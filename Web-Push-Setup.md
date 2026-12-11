# Web Push setup

**What you'll do.** You make a VAPID key pair once, give it to `Hexta.PushCampaigns.WebPush` without committing the
private key, and add the browser side: a service worker and a "Turn on notifications" button that subscribes the
browser and sends the subscription to your server. Then you send a notification to your own browser.

Web Push is the standard way to send notifications to browsers (Chrome, Edge, Firefox, Safari). It needs no Firebase.
Your server signs each request with a **VAPID key pair**. Each browser gives you a **subscription** (an address and
two keys); that subscription is the browser's device token.

## Before you start

- `Hexta.PushCampaigns.WebPush` installed (see [Installation](Installation)).
- A web page served over **https** (or `http://localhost` while you develop). Browsers allow push only there.
- A contact address for the push services: a `mailto:` address or an `https:` page, for example
  `mailto:support@example.com`.

## Step 1: generate a VAPID key pair (once)

Either run the Web Push sample:

```bash
cd samples/Hexta.PushCampaigns.Sample.WebPush
dotnet run -- generate-keys
```

```text
PublicKey:  BN3x...   (87 characters)
PrivateKey: q7Kd...   (43 characters)
```

or call it in code once and copy the values:

```csharp
using Hexta.PushCampaigns.WebPush;

var keys = VapidKeyPair.Generate();
Console.WriteLine(keys.PublicKey);
Console.WriteLine(keys.PrivateKey);
```

Make **one pair per environment** (development, staging, production) and keep it.

## Step 2: configure the provider

The options class is `WebPushProviderOptions`, section `PushCampaigns:WebPush` (`WebPushProviderOptions.SectionName`).

| Setting | Default | Meaning |
|---|---|---|
| `Subject` | required | `mailto:` address or `https:` URL where push services can contact you |
| `PublicKey` | required | The VAPID public key. Not secret: the browser needs it too. |
| `PrivateKey` | required | The VAPID private key. **A secret.** |
| `DefaultTimeToLive` | 28 days | How long a push service keeps a message for an offline browser (0 to 28 days) |
| `DefaultUrgency` | none (treated as normal) | `VeryLow`, `Low`, `Normal` or `High`, when the notification sets no `Priority` |
| `DefaultTopic` | none | Replaces an undelivered older message with the same topic (1–32 letters, digits, `-`, `_`) |
| `AllowedEndpointHosts` | Google, Mozilla, Microsoft and Apple push services | The push-service hosts the server may call |
| `MaxConcurrentRequests` | 10 | Requests sent at once in one provider call (1–64) |

Put the non-secret parts in `appsettings.json`:

```json
{
  "PushCampaigns": {
    "WebPush": {
      "Subject": "mailto:support@example.com",
      "PublicKey": "<public key>"
    }
  }
}
```

Put the private key in an environment variable or secret store, **never** in a committed file:

```bash
export PushCampaigns__WebPush__PrivateKey="<private key>"
```

Register the provider:

```csharp
using Hexta.PushCampaigns.WebPush;

builder.Services.AddPushCampaigns(builder.Configuration.GetSection(PushCampaignsOptions.SectionName))
    .AddWebPush(builder.Configuration.GetSection(WebPushProviderOptions.SectionName));
```

With Firebase as well, set `PushCampaigns:DefaultProvider` (see
[Sending notifications](Sending-Notifications#phones-and-browsers-in-one-send-several-providers)).

## Step 3: give the public key to your page

The page needs the public key to subscribe. The sample serves it like this:

```csharp
app.MapGet("/vapid-public-key", (IConfiguration configuration) =>
    Results.Ok(new { publicKey = configuration[$"{WebPushProviderOptions.SectionName}:PublicKey"] }));
```

## Step 4: add a service worker

Save this as `wwwroot/sw.js` (from the Web Push sample). The library sends `{"notification":{…}}` for a visible
message and `{"data":{…}}` for a data-only one. A tap link arrives in `notification.data.link`.

```js
self.addEventListener('push', (event) => {
  const payload = event.data ? event.data.json() : {};
  if (!payload.notification) {
    console.log('Data-only push', payload.data);
    return;
  }

  const { title, ...options } = payload.notification;
  event.waitUntil(self.registration.showNotification(title ?? '', options));
});

self.addEventListener('notificationclick', (event) => {
  event.notification.close();
  const link = event.notification.data && event.notification.data.link;
  if (link) {
    event.waitUntil(clients.openWindow(link));
  }
});
```

The payload has the same shape Angular's service worker understands, so an Angular app can use `ngsw-worker.js` for
plain notifications like these.

**Campaign pushes are different:** they carry the page to open in `data.url`, and the service worker also reports
"delivered" and "opened". Angular's own service worker doesn't follow campaign taps, so use your own service worker
for campaigns: the one on the [Angular](Angular) page works in any web app.

## Step 5: subscribe the browser

Browsers only ask for permission after a click. This is the Web Push sample's page script:

```js
function toBytes(base64Url) {
  const padded = base64Url + '='.repeat((4 - (base64Url.length % 4)) % 4);
  const base64 = padded.replace(/-/g, '+').replace(/_/g, '/');
  return Uint8Array.from(atob(base64), (character) => character.charCodeAt(0));
}

document.getElementById('subscribe').addEventListener('click', async () => {
  const registration = await navigator.serviceWorker.register('/sw.js');
  const { publicKey } = await (await fetch('/vapid-public-key')).json();
  const subscription = await registration.pushManager.subscribe({
    userVisibleOnly: true,
    applicationServerKey: toBytes(publicKey),
  });
  await fetch('/subscriptions', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(subscription),
  });
});
```

With campaigns, use `subscribeToWebPush` from `@hexta/push-campaigns-core` instead. It asks for permission,
registers the service worker, subscribes and sends `PUT /devices` for you (see [Core client](Core-Client)).

## Step 6: store the subscription as a token

On the server, turn the subscription into the one canonical token and store it:

```csharp
// json: the text the page posted (JSON.stringify(subscription))
if (!WebPushSubscription.TryParse(json, out var subscription))
{
    return Results.BadRequest(new { message = "Not a valid push subscription." });
}

var token = subscription.ToToken(); // {"endpoint":"…","keys":{"p256dh":"…","auth":"…"}}
```

`ToToken()` always writes the same form, so one browser is always one token. Send to it like any other device:
`PushNotification.ToDevice(token, "Order ready", "Your order #1042 is packed")`.

## Keep the same keys

A browser subscription is tied to the public key it was made with. **If you change the keys, every existing
subscription stops working**, and each browser has to subscribe again.

When a push service refuses a subscription with 403, the library has to decide: was the subscription made with
another key, or are **your** keys wrong? It decides like this (version 0.9.2 and later):

1. **Your keys have already worked at that push service** (at least one browser there got a message since the app
   started): the 403 means that one subscription was made with another key. It is flagged for removal
   (`ShouldRemoveToken`).
2. **Your keys haven't worked there yet:** the library can't tell, so it keeps the subscription, reports
   `AuthenticationFailed` and logs warning 206 (`Web Push: ... refused ... before this server's VAPID keys had worked
   there`).
3. **Every browser in one call (at least two) is refused, or the answer names the JWT:** it's your keys.
   `AuthenticationFailed`, subscriptions kept, one warning.

So a key mistake can't wipe your list, even during a campaign, which sends to one browser at a time. Each push
service (Google, Mozilla, Apple, Microsoft) is judged separately.

If you changed the keys on purpose, the old subscriptions can never receive messages. They are removed once browsers
that subscribed with the new key start getting messages from the same push service.

## Check it works

1. Generate keys (step 1) and set them for the sample:

   ```bash
   cd samples/Hexta.PushCampaigns.Sample.WebPush
   export PushCampaigns__WebPush__PublicKey="<public key>"
   export PushCampaigns__WebPush__PrivateKey="<private key>"
   dotnet run --urls http://localhost:5090
   ```

2. Open http://localhost:5090/ and press **Turn on notifications**. Allow notifications. The page says
   "Notifications are on for this browser."
3. Send one (the sample's `requests.http` has it):

   ```bash
   curl -X POST http://localhost:5090/notify -H "Content-Type: application/json" \
     -d '{"title":"Order ready","body":"Your order #1042 is packed","link":"http://localhost:5090/?order=1042"}'
   ```

4. The notification appears, and the answer has `"succeeded": 1`. The sample keeps subscriptions in memory, so after
   a restart, subscribe again.

## Common problems

| Message | What to do |
|---|---|
| `PushCampaigns:WebPush:Subject is required: a mailto: address or an https: URL where push services can contact you.` | Set `Subject`. |
| `PushCampaigns:WebPush:PublicKey and PushCampaigns:WebPush:PrivateKey are required (URL-safe base64). ...` | Set both keys (step 2). Check the environment variable names. |
| `PushCampaigns:WebPush:PublicKey and PushCampaigns:WebPush:PrivateKey are not a valid VAPID key pair ...` | The two keys are not from the same pair, or one was cut short. Copy both again. |
| `AuthenticationFailed`: `The push service rejected the VAPID authorization.` | The keys changed, or the page subscribed with a different public key. |
| `InvalidToken`: `The token is not a valid Web Push subscription.` | Store the whole subscription JSON (`endpoint`, `keys.p256dh`, `keys.auth`). |
| `InvalidToken`: `The subscription's endpoint is not an allowed push service.` | Add the host to `AllowedEndpointHosts`. |
| `Browsers can only open https links (http only on this computer for testing).` | Use an `https://` `Link`; app links like `exampleshop://` don't work in browsers. |
| `The WebPush provider cannot send to a topic target.` | Topics are Firebase only. Send to a list of subscriptions. |
| `The data key "onActionClick" is reserved for the Web Push tap action.` | Rename that key in `Data`. |

## Next

- [Sending notifications](Sending-Notifications) — results, errors and retries.
- [Core client](Core-Client) — `subscribeToWebPush` for your web app.
- [Going to production](Going-to-Production) — keep the keys safe.
