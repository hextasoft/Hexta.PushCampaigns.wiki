# Flutter (`hexta_push`)

## What you'll do

You will add the `hexta_push` package to a Flutter app so it receives campaign pushes. On Android it creates your
notification channels and draws each campaign with a big picture (a separate one for dark mode when the campaign has
one). On both phones it registers the device with its language and time zone, reports "delivered" and "opened", and
hands you the link when someone taps. For pictures and "delivered" on iPhone, also follow [iPhone Setup](iPhone-Setup).

## How the Flutter package talks to the API

`hexta_push` is Dart. It does not use the npm [core module](Core-Client), but it works with the same HTTP routes
(see [HTTP API](HTTP-API)). The package makes only one HTTP call itself: the "delivered" report. Every other call is
made by **your app**, inside callbacks you give the package, with your own HTTP client, base URL and sign-in.

| hexta_push | Route | Who calls it | Sign-in |
| --- | --- | --- | --- |
| `onToken(registration)`: at start-up, on a new token, on `refreshRegistration()`, when language or time zone changes | `PUT /devices` with `registration.toJson()` | Your app | Yes |
| `unregister()` on sign-out (deletes the Firebase token on the phone) | `DELETE /devices` with `{ "token" }` | Your app | Yes |
| `onOpen(campaignId, openToken: ...)` on a tap | `POST /opened` with `{ "campaignId", "openToken" }` | Your app | No (the token is signed) |
| `deliveredUrl` when a campaign arrives on Android | `POST /delivered` with `{ "campaignId", "openToken" }` | The package | No |
| `HextaPushDeliveredURL` in the iPhone extension | `POST /delivered` | The extension | No |
| `setChannelEnabled('offers', enabled: false)` → `onPreferenceChanged` | `PUT /preferences` with `{ "offers": false }` | Your app | Yes |

So there is no "base URL" setting in the package. You set it in your own API code, and you give `deliveredUrl` as a
full https address: your base plus `/delivered`, for example `https://api.example.com/api/push/delivered`.

## Before you start

- Flutter 3.44 or later (Dart 3.12 or later), iOS 13 or later.
- A Firebase project with Cloud Messaging, and your server set up to send through it. See [Firebase Setup](Firebase-Setup).
- `firebase_core` and `firebase_messaging` set up in the app, following
  [Add Firebase to your Flutter app](https://firebase.google.com/docs/flutter/setup). The package uses
  `firebase_messaging` ^16.4.1 and `flutter_local_notifications` ^22.2.0.
- Your server's campaign routes, for example `https://api.example.com/api/push`.

## Steps

### 1. Add the package

There is no pub.dev release; add it from the repository at a release tag:

```yaml
# pubspec.yaml
dependencies:
  hexta_push:
    git:
      url: https://github.com/hextasoft/Hexta.PushCampaigns.git
      ref: v0.9.1
      path: clients/flutter/hexta_push
```

Then run `flutter pub get`. The package has a small native part (Java and Swift) for the time zone, dark mode and the
cache folder. Flutter links it in; there is nothing to set up.

### 2. Add the Android Firebase file

In the Firebase console, add an Android app with your package id (for example `com.example.shop`). Download its
`google-services.json` and put it in `android/app/`. Never commit secrets or paste this file anywhere public. The
FlutterFire guide linked above covers the Gradle plugin.

### 3. Turn on core library desugaring

`flutter_local_notifications` needs it. In `android/app/build.gradle.kts`:

```kotlin
android {
    compileOptions {
        isCoreLibraryDesugaringEnabled = true
    }
}

dependencies {
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.4")
}
```

### 4. Add a notification icon

Add a small white-on-transparent icon as a drawable, for example `android/app/src/main/res/drawable/ic_stat_notify.png`.
Without one, the package uses `@mipmap/ic_launcher`.

### 5. Build the configuration in one function

The background handler needs the same configuration, so build it in a top-level function:

```dart
HextaPushConfig buildPushConfig() => HextaPushConfig(
  channels: const [
    HextaPushChannel(id: 'orders', name: 'Orders', importance: HextaPushImportance.high),
    HextaPushChannel(id: 'offers', name: 'Offers and tips', description: 'Offers, new features and tips'),
  ],
  defaultChannelId: 'offers',
  androidIcon: '@drawable/ic_stat_notify',
  color: const Color(0xFF1565C0),
  // PUT /devices. Throw if the call fails: it is tried again later.
  onToken: (registration) => api.putDevice(registration.toJson()),
  // POST /opened. Test sends have no open token: skip them.
  onOpen: (campaignId, {openToken, link}) async {
    if (openToken != null) await api.postOpened(campaignId, openToken);
  },
  // POST /delivered, sent by the package itself.
  deliveredUrl: Uri.parse('https://api.example.com/api/push/delivered'),
  // A configured link key ("plan") or an https address.
  onLink: (link) => router.go(routeForLink(link)),
  // PUT /preferences { "offers": false }
  onPreferenceChanged: (channelId, {required bool enabled}) => api.putPreferences({channelId: enabled}),
  holdLinksUntilReady: true,     // links wait for push.ready()
);
```

`api`, `router` and `routeForLink` are your own code. The server sends campaigns on the Android channel
`PushCampaigns:Campaigns:Channel:AndroidChannelId`, which is `offers` by default, so keep an `offers` channel.
Never change a channel id once shipped: Android keeps the old channel and its importance.

`HextaPush(...)` throws `HextaPushConfigException` listing every problem (for example a default channel that is not
in the list, or a `deliveredUrl` that is not https).

### 6. Start it in `main`

```dart
@pragma('vm:entry-point')
Future<void> onBackgroundPush(RemoteMessage message) async {
  if (await HextaPush.handleBackgroundMessage(message, buildPushConfig())) return;
  // your app's own background pushes
}

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp();
  FirebaseMessaging.onBackgroundMessage(onBackgroundPush);
  final push = HextaPush(buildPushConfig());
  await push.init();
  runApp(MyApp(push: push));
  push.ready();                  // once the router and sign-in are ready
}
```

`init()` creates the channels, asks for permission, gets the token and listens for taps, including the tap that
started the app. In the background handler your callbacks are not called (it runs in a separate isolate), but the
push is drawn and "delivered" is reported.

### 7. Ask for permission at the right moment (Android 13+ and iPhone)

By default `init()` asks at start-up. To ask later, set `requestPermissionOnInit: false` and call:

```dart
final allowed = await push.requestPermission();   // true when allowed
```

### 8. Register only while someone is signed in

`PUT /devices` needs a signed-in person. Start paused, and switch on after sign-in:

```dart
HextaPushConfig(/* ... */ registrationEnabled: false);

await push.setRegistrationEnabled(enabled: true);    // after sign-in: sends the registration at once
await push.setRegistrationEnabled(enabled: false);   // after sign-out
await push.unregister();                             // also call DELETE /devices with { "token" } first
```

The registration body is:

```json
{ "token": "...", "platform": "android", "language": "ta-IN", "timeZone": "Asia/Kolkata" }
```

`language` is your app's language if you give `language: () => settings.appLanguage`, otherwise the phone's.
`timeZone` is left out when the phone can't tell. Both are sent again when they change (checked when the app comes
back to the foreground). Call `push.refreshRegistration()` after the person changes the app's language.

### 9. Handle taps and links

On a tap the package calls `onOpen` (report "opened") and then `onLink` with the link as the server sent it. With
`holdLinksUntilReady: true`, the link waits until you call `push.ready()`. Unsafe links (`javascript:`, `data:`,
`file:`, `intent:`, plain `http:`) are dropped. For every data key of the message, add `onTap: (message) { ... }`.

If your app already has its own push code, set `appForwardsEvents: true`, pass your plugin as
`HextaPush(config, notifications: plugin)` and forward events:

```dart
FirebaseMessaging.onMessage.listen((message) async {
  if (await push.handleForegroundMessage(message)) return;
  // your own
});
FirebaseMessaging.onMessageOpenedApp.listen((message) {
  if (push.handleOpenedMessage(message)) return;
  // your own
});
// A tap on your own local notifications plugin:
if (push.handleNotificationPayload(response.payload)) return;
```

### 10. Offer an "offers off" switch

```dart
await push.setChannelEnabled('offers', enabled: false);   // calls onPreferenceChanged → PUT /preferences
await push.openNotificationSettings();                     // the system settings for this app
final allowed = await push.isChannelAllowedBySystem('offers');   // Android: false if blocked there
```

The server opt-out is what stops campaigns. On Android you can also give `isChannelEnabled` (read from storage, as it
runs in the background too) so the package skips drawing on a channel the person turned off.

## Pictures and sounds

- Android downloads the picture (https only, status 200, a picture type, within `imageTimeout` of 8 seconds and
  `imageMaxBytes` of 1 MB). If it fails, the notification shows as plain text.
- A phone in dark mode shows `imageDark`, others `image`; each falls back to the other.
- There is no custom sound setting. On Android the channel's importance decides: `low` is silent, `normal` and `high`
  play the default sound, and `high` also pops up. Importance is fixed once the channel exists on a phone.

## Check it works

1. Run on a real phone. Check that your server received `PUT /devices` with `platform`, `language` and `timeZone`.
2. In the campaign editor, use **Send a test to me**. The notification appears on the `offers` channel.
3. Send a real campaign with a picture and a link to yourself, with the app closed. The big picture shows.
4. Tap it. The app opens on the link's screen, and the report shows the campaign as delivered and opened.

## Common problems

| Problem | What to check |
| --- | --- |
| No notification while the app is closed (Android) | `FirebaseMessaging.onBackgroundMessage` is set before `runApp`, and the handler has `@pragma('vm:entry-point')`. |
| Shown twice, or without a big picture | The push has a `notification` block. Campaign pushes to Android are data only. |
| "onToken failed" in the log on every start | Nobody is signed in: start with `registrationEnabled: false`. |
| Delivered stays 0 on Android | `deliveredUrl` missing or not https, or the push has no `openToken` (test sends never have one). |
| Build error about desugaring | Step 3. |
| Nothing arrives after "Force stop" in Android settings | Android delivers no pushes to a force-stopped app until it is opened again. Swiping it away is fine. |

## Next

- [iPhone Setup](iPhone-Setup) for pictures and "delivered" on iPhone.
- [Delivery Reports](Delivery-Reports), [Languages, Time Zones and Quiet Hours](Languages-Time-Zones-and-Quiet-Hours),
  [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
- [Package README](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/clients/flutter/hexta_push/README.md).
