# Firebase setup

**What you'll do.** You create (or choose) a Firebase project, add your Android and iPhone apps to it, download a
service-account key, and tell `Hexta.PushCampaigns.Firebase` where to find that key without putting it in source
control. Then you check the setup with a dry run that sends nothing to phones.

Firebase Cloud Messaging (FCM) is Google's free push service. It delivers to Android phones, and to iPhones through
Apple's service (APNs). Your server talks to FCM with a **service-account key**; your app gets a **registration
token** from FCM and sends it to your server.

## Before you start

- A Google account.
- `Hexta.PushCampaigns.Firebase` installed (see [Installation](Installation)).
- Your app's Android package name (for example `com.example.shop`) and/or iPhone bundle id.

## Step 1: create or choose a Firebase project

1. Open the [Firebase console](https://console.firebase.google.com/).
2. Choose **Create a project** (or open an existing one).
3. Note the **project id** (for example `example-shop-1a2b3`). You can see it in **Project settings → General**.

Use one Firebase project per environment if you can (one for testing, one for production). A token from one project
can never receive messages from another.

## Step 2: add your apps

1. In the project, choose **Add app → Android**, enter your package name and download `google-services.json`. It goes
   into your Android app, not your server.
2. For iPhones, choose **Add app → Apple**, enter your bundle id and download `GoogleService-Info.plist`. iPhones also
   need an APNs key uploaded to Firebase; see [iPhone setup](iPhone-Setup).
3. Set up the app side with [Flutter](Flutter) (or Firebase's own guide for your framework). The app gets a
   registration token and sends it to your server.

## Step 3: download a service-account key

1. In **Project settings → Service accounts**, choose **Generate new private key**.
2. Save the JSON file **outside your repository**, for example `/secure/example-shop-firebase-key.json`.

This file is a secret: anyone who has it can send pushes as you. Never commit it, never paste it in an issue.

## Step 4: tell the library where the key is

The options class is `FirebasePushOptions`. Its configuration section is `PushCampaigns:Firebase`
(`FirebasePushOptions.SectionName`). Set **exactly one** credential source:

| Setting | What it holds | Good for |
|---|---|---|
| `CredentialFile` | The path of the key file | A server where you can place a file |
| `CredentialJson` | The key's JSON, **or base64 of the JSON** | An environment variable or secret store |
| `UseApplicationDefaultCredentials` | `true` to use Google's Application Default Credentials (`GOOGLE_APPLICATION_CREDENTIALS`, workload identity on Google Cloud, or `gcloud` login) | Google Cloud, or a developer machine |
| `Credential` (code only) | A `GoogleCredential` you made in code, for example from a secret manager | Custom secret stores |

Other settings:

| Setting | Default | Meaning |
|---|---|---|
| `ProjectId` | from the key | The Firebase project id. Needed only when the credential doesn't contain it. |
| `DryRun` | `false` | Firebase checks each message but delivers nothing. For tests and staging. |

Register the provider with the section:

```csharp
builder.Services.AddPushCampaigns(builder.Configuration.GetSection(PushCampaignsOptions.SectionName))
    .AddFirebase(builder.Configuration.GetSection(FirebasePushOptions.SectionName));
```

`FirebasePushOptions` is in the namespace `Hexta.PushCampaigns.Firebase`. You can also set the options in code:

```csharp
builder.Services.AddPushCampaigns()
    .AddFirebase(x => x.CredentialFile = "/secure/example-shop-firebase-key.json");
```

If your app already creates a `FirebaseApp` (for example for Firebase sign-in), pass it instead:
`.AddFirebase(firebaseApp)`. The library never deletes an app you pass in. Don't set other credentials then.

## Step 5: keep the key safe

Put the setting in an environment variable or a secret store, never in a committed `appsettings.json`. Double
underscores stand for `:` in environment variable names.

```bash
# A file on the server
export PushCampaigns__Firebase__CredentialFile=/secure/example-shop-firebase-key.json

# Or the key itself, as base64 (one line, easy to put in a secret store)
export PushCampaigns__Firebase__CredentialJson="$(base64 -w0 example-shop-firebase-key.json)"
```

On your own machine, .NET user secrets work too (they are read in the Development environment):

```bash
dotnet user-secrets init        # once per project
dotnet user-secrets set PushCampaigns:Firebase:CredentialFile /secure/example-shop-firebase-key.json
```

The library never logs credentials, and its error messages name the setting, never its value.

## Check it works

The Firebase sample `samples/Hexta.PushCampaigns.Sample.MinimalApi` turns on `DryRun` in Development, so Firebase
checks your messages but no phone receives anything.

1. In the sample folder, set your credentials. Its `appsettings.json` uses Application Default Credentials; to use a
   key file instead, turn that off and set the file:

   ```bash
   export ASPNETCORE_ENVIRONMENT=Development     # turns on DryRun (appsettings.Development.json)
   export PushCampaigns__Firebase__UseApplicationDefaultCredentials=false
   export PushCampaigns__Firebase__CredentialFile=/secure/example-shop-firebase-key.json
   export PushCampaigns__Firebase__ProjectId=example-shop-1a2b3
   ```

2. Run it: `dotnet run --urls http://localhost:5080`.
3. Send `POST /notify/device` with a real token from your test app (the sample's `requests.http` has the request).
4. A good answer has `"succeeded": 1`. A made-up token comes back as a failure: that also proves the credentials work,
   because Firebase answered.
5. When that works, turn `DryRun` off and send again. The phone shows the notification.

## Common problems

| Message | What to do |
|---|---|
| `No Firebase credentials are configured. Set exactly one of PushCampaigns:Firebase:CredentialJson, PushCampaigns:Firebase:CredentialFile or PushCampaigns:Firebase:UseApplicationDefaultCredentials, ...` | Set one source (step 4). Check the environment variable name has double underscores. |
| `More than one Firebase credential source is set (...). Set exactly one.` | Remove the extra ones. The sample's `appsettings.json` sets `UseApplicationDefaultCredentials: true`, so set it to `false` when you use a file or JSON. |
| `PushCampaigns:Firebase:CredentialJson is not a valid service-account key (expected the key's JSON, or base64 of it).` | Use the whole downloaded file, or base64 of it on one line. |
| `The file named in PushCampaigns:Firebase:CredentialFile does not exist.` | Check the path, and that the app's user can read it. |
| `AuthenticationFailed`: `Firebase rejected the credentials.` | The key was deleted or is from another project. Make a new key. |
| `AuthorizationFailed`: `The credentials lack permission to send with Firebase Cloud Messaging.` | Use the Firebase Admin SDK service account from step 3. |
| `AuthenticationFailed`: `The APNs certificate or web push key in the Firebase project is missing or invalid.` | Upload the APNs key for iPhones ([iPhone setup](iPhone-Setup)). |
| `TokenNotRegistered`: `The device token belongs to a different Firebase project.` | The app uses another project's `google-services.json`. |
| With `UseApplicationDefaultCredentials`, the first send throws instead of returning a result | No default credentials were found on this machine. They are looked up at the first send, not at start-up. Set `GOOGLE_APPLICATION_CREDENTIALS` or log in with `gcloud`. |

## Next

- [Sending notifications](Sending-Notifications) — targets, results and retries.
- [iPhone setup](iPhone-Setup) — APNs for iPhones.
- [Flutter](Flutter) — the app side.
- [Going to production](Going-to-Production).
