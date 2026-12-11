# iPhone Setup

## What you'll do

You will make campaign pushes reach a Flutter app on iPhone, with their picture, and report "delivered". You will
connect Apple's push service to Firebase with an APNs key, turn on the Push Notifications capability, and add a
Notification Service Extension: a small piece of Swift that iOS runs when a push arrives. It downloads the picture,
attaches it, and tells your server the push arrived. Do the [Flutter](Flutter) steps first.

## Before you start

- A Mac with Xcode, and a paid Apple Developer account (push notifications need one).
- A real iPhone. See "Test on a real iPhone" below for why the simulator is not enough.
- The Flutter app already uses `hexta_push` and `firebase_messaging`, with `Firebase.initializeApp()` in `main`.
- Your server's "delivered" address, for example `https://api.example.com/api/push/delivered` (your mapping plus
  `/delivered`). It must be https.

## How it works

- For iPhone, the server sends each campaign as an alert (title and text) plus the data keys (`campaignId`, `image`,
  `imageDark`, `link`, `openToken`...), with `"mutable-content": 1` on **every** campaign push.
- `mutable-content` lets iOS run your Notification Service Extension before showing the push. The extension:
  - picks the picture for the phone's mode: `imageDark` in dark mode, `image` otherwise; each falls back to the other;
  - downloads it (https only, status 200, JPEG, PNG or GIF, at most 1 MB, within 15 seconds) and attaches it;
  - sends `POST` to your "delivered" address with `{ "campaignId", "openToken" }` (one try, 4 seconds, no sign-in).
- If anything fails, the notification is still shown, just without the picture.
- iOS draws the notification itself, so on iPhone there is no Android-style channel. The server's opt-out
  (`PUT /preferences` with `{ "offers": false }`) is what stops campaigns.

The extension uses only Apple frameworks: no pods, no Firebase SDK and no App Group.

## Steps

### 1. Create an APNs key and add it to Firebase

Firebase needs an Apple Push Notification service (APNs) authentication key to send to iPhones.

1. In your Apple Developer account, create a key with the Apple Push Notifications service enabled, and download the
   `.p8` file. See Apple's guide:
   [Establishing a token-based connection to APNs](https://developer.apple.com/documentation/usernotifications/establishing-a-token-based-connection-to-apns).
2. In the Firebase console, open your project settings, go to Cloud Messaging, and upload the key under your Apple
   app, with its Key ID and your Team ID. See
   [Firebase: set up a Flutter Cloud Messaging client](https://firebase.google.com/docs/cloud-messaging/flutter/client).

Keep the `.p8` file private. Never commit it.

### 2. Add the iPhone Firebase file

Add an iOS app in Firebase with your bundle id (for example `com.example.shop`), download `GoogleService-Info.plist`,
and add it to the `Runner` target, as the
[FlutterFire setup guide](https://firebase.google.com/docs/flutter/setup) describes.

### 3. Turn on Push Notifications for the app

Open `ios/Runner.xcworkspace` in Xcode. Select the **Runner** target, then **Signing & Capabilities**, and add the
**Push Notifications** capability.

Campaign pushes are visible alerts, not silent pushes, so this package does not need Background Modes. Add
**Background Modes** only if Firebase's guide or your own silent pushes need it.

### 4. Add the Notification Service Extension target

1. In Xcode (with the workspace open), choose **File → New → Target… → iOS → Notification Service Extension → Next**.
2. Product Name: `NotificationService`. Team: your app's team. Language: **Swift**. Embed in Application: **Runner**.
   Click **Finish**.
3. When Xcode asks to activate the new scheme, choose **Cancel** (keep building Runner).

### 5. Copy in the extension code

Replace the generated `NotificationService/NotificationService.swift` with
[`NotificationService.swift`](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/clients/flutter/hexta_push/ios_extension/NotificationService.swift)
from the repository. Check that the generated `Info.plist` has the `NSExtension` keys shown in the repository's
[`Info.plist`](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/clients/flutter/hexta_push/ios_extension/Info.plist).

### 6. Set the "delivered" address

In the extension's `Info.plist`, add the key `HextaPushDeliveredURL` (type String) with your https address:

```xml
<key>HextaPushDeliveredURL</key>
<string>https://api.example.com/api/push/delivered</string>
```

Use the same address you give `HextaPushConfig.deliveredUrl` in the app. Without the key nothing is reported, but the
picture still works. For flavours, set the value from a build setting, such as `$(HEXTA_PUSH_DELIVERED_URL)`,
defined per configuration.

### 7. Set the deployment target and bundle id

Select the **NotificationService** target, then **General**:

- **Minimum Deployments**: the same iOS version as Runner.
- **Bundle Identifier**: your app's id plus `.NotificationService`, for example `com.example.shop.NotificationService`.
  It must start with the app's bundle id.

With flavours (one bundle id per configuration), set `PRODUCT_BUNDLE_IDENTIFIER` per configuration in the
extension's **Build Settings**, and add the same configurations to the extension target if Xcode didn't.

### 8. Sign the extension

In the extension's **Signing & Capabilities**, choose the same team. With automatic signing, Xcode makes the profile.
With manual signing or fastlane match, create an App ID and provisioning profiles (development and App Store) for the
extension's bundle id. The extension needs no capabilities: no Push Notifications and no App Groups.

### 9. Fix the build phase order

Select the **Runner** target → **Build Phases**. Drag **Embed Foundation Extensions** (or **Embed App Extensions**)
above **Thin Binary** and the Flutter **Run Script** phases. Otherwise the build fails with "Cycle inside Runner".

### 10. Keep the picture limit in step

The extension's limit is `maxBytes` (1 MB) in `NotificationService.swift`. Keep it the same as the server's picture
limit and the app's `HextaPushConfig.imageMaxBytes`. See [Pictures](Pictures).

## Test on a real iPhone

Use a real iPhone. Firebase can only give a token once Apple has given the phone an APNs token; the package waits up
to 10 seconds for it at start-up and gives up when none comes (for example on a simulator, or offline). Then no
`PUT /devices` is sent and no campaign can reach that device.

1. Connect the iPhone and run `flutter run`.
2. Allow notifications when asked. Check that your server received `PUT /devices` with `"platform": "ios"`.
3. Close the app. Send a campaign with a picture to yourself.
4. The notification shows with the picture. Long-press it to see it large.
5. Open the campaign's delivery report: "Delivered" counts your iPhone.
6. Tap the notification. The app opens on the link's screen, and "Opened" counts it.

A test send (**Send a test to me**) shows the picture too, but it carries no open token, so it is never counted as
delivered or opened.

## Limits

- iOS stops the extension after about 30 seconds. The notification is then shown without the picture.
- The notification waits for the picture and the "delivered" report (at most 4 seconds) before it shows. On a slow
  connection a push can appear a few seconds later.
- "Delivered" on iPhone is best effort. It is not sent when the app has no extension, when the push has no
  `mutable-content`, when iOS stops the extension first (low memory, Low Power Mode) or when the phone is offline.
- Campaign pushes are visible alerts, which iOS shows itself, so they still arrive when the app is closed or swiped
  away. Silent (background) pushes are different and are not used for campaigns.
- A tap always reports "opened", and the server counts every opened message as delivered, so "Delivered" is never
  below "Opened".
- Dark mode is read from the system. When an extension can't tell, the light picture is used.

## Common problems

| Problem | What to check |
| --- | --- |
| No token, no `PUT /devices` | Running on a simulator; APNs key not uploaded to Firebase; Push Notifications capability missing. |
| "Cycle inside Runner" build error | Step 9. |
| Notification shows, but no picture | Extension missing or not embedded; picture not https, over 1 MB or not JPEG/PNG/GIF; slow network. |
| Picture shows, but Delivered stays 0 | `HextaPushDeliveredURL` missing or not https; it was a test send. |
| Signing error for the extension | Its bundle id must start with the app's id, and it needs its own provisioning profile. |

## Next

- [Flutter](Flutter), [Firebase Setup](Firebase-Setup), [Delivery Reports](Delivery-Reports), [Pictures](Pictures).
- [Extension README](https://github.com/hextasoft/Hexta.PushCampaigns/blob/main/clients/flutter/hexta_push/ios_extension/README.md).
