# Installation

**What you'll do.** You pick the packages that match what you want to build, add them to your project, and check the
few extra things some of them need (SkiaSharp on Linux, EF Core versions). Each package brings the packages it needs,
so you only add the ones in your row of the table below.

## Before you start

- An app on **.NET 8, .NET 10 or .NET 11**. Every .NET package targets all three.
- The `dotnet` command line, or your IDE's package manager.

## Step 1: choose your packages

| You want to… | Add these packages |
|---|---|
| Send pushes to **phones only** (Android, iPhone) | `Hexta.PushCampaigns.Firebase` |
| Send pushes to **browsers only**, without Firebase | `Hexta.PushCampaigns.WebPush` |
| Send to **phones and browsers** | `Hexta.PushCampaigns.Firebase` and `Hexta.PushCampaigns.WebPush` |
| Run **campaigns** (languages, audiences, scheduling, reports) | add `Hexta.PushCampaigns.Campaigns` |
| Keep campaigns, devices and results in **your own database** with EF Core | add `Hexta.PushCampaigns.EntityFrameworkCore` |
| Expose the **HTTP endpoints** for the campaign pages, apps and browsers, and send due campaigns in the background | add `Hexta.PushCampaigns.AspNetCore` |
| **Resize uploaded pictures** to 1024 × 512 JPEG | add `Hexta.PushCampaigns.Images.SkiaSharp` |
| Build campaign pages in **Angular** | npm `@hexta/push-campaigns` ([Angular](Angular)) |
| Build campaign pages in **React** | npm `@hexta/push-campaigns-react` ([React](React)) |
| Build your own web pages, or subscribe a browser to Web Push | npm `@hexta/push-campaigns-core` ([Core client](Core-Client)) |
| Receive campaign pushes in a **Flutter** app | `hexta_push` from git ([Flutter](Flutter)) |

What each package brings with it:

| Package | Depends on |
|---|---|
| `Hexta.PushCampaigns` | Microsoft.Extensions DI, Logging and Options abstractions only |
| `Hexta.PushCampaigns.Firebase` | the core and `FirebaseAdmin` (the official Firebase Admin SDK) |
| `Hexta.PushCampaigns.WebPush` | the core and `Microsoft.Extensions.Http`; no third-party library |
| `Hexta.PushCampaigns.Campaigns` | the core |
| `Hexta.PushCampaigns.EntityFrameworkCore` | `Campaigns` and `Microsoft.EntityFrameworkCore.Relational` |
| `Hexta.PushCampaigns.AspNetCore` | `Campaigns` and the ASP.NET Core shared framework |
| `Hexta.PushCampaigns.Images.SkiaSharp` | `Campaigns` and `SkiaSharp` |

You never need to add `Hexta.PushCampaigns` (the core) yourself when you add a provider: it comes with it. You do
need **at least one provider** (Firebase or Web Push). Without one, the app stops at start-up.

## Step 2: add the packages

Example: a web app that sends campaigns to phones and browsers, keeps them in its own database and resizes pictures.

```bash
dotnet add package Hexta.PushCampaigns.Firebase
dotnet add package Hexta.PushCampaigns.WebPush
dotnet add package Hexta.PushCampaigns.Campaigns
dotnet add package Hexta.PushCampaigns.EntityFrameworkCore
dotnet add package Hexta.PushCampaigns.AspNetCore
dotnet add package Hexta.PushCampaigns.Images.SkiaSharp
```

To pin the version, add `--version 0.9.1`.

## Step 3: check your EF Core version (storage package only)

`Hexta.PushCampaigns.EntityFrameworkCore` asks for the EF Core version that matches your target framework:

| Your app targets | EF Core needed |
|---|---|
| .NET 8 | EF Core 8 (8.0.34 or later) |
| .NET 10 | EF Core 10 (10.0.15 or later) |
| .NET 11 | EF Core 10.0.15 or later, so EF Core 10 and EF Core 11 both work |

Your database provider (Npgsql, SQL Server, SQLite and so on) must be on the same EF Core major version.

## Step 4: SkiaSharp on Linux (picture package only)

`Hexta.PushCampaigns.Images.SkiaSharp` uses SkiaSharp (MIT). SkiaSharp's native library comes in a separate package.

- **Windows and macOS:** nothing to do; SkiaSharp brings it.
- **Linux, including Docker containers:** add the native package to your **application** project:

  ```bash
  dotnet add package SkiaSharp.NativeAssets.Linux.NoDependencies
  ```

  This one needs no system `fontconfig`. Use the same version as the `SkiaSharp` package your build resolves
  (0.9.1 is built against SkiaSharp 4.153.1).

## Step 5: install the web or Flutter clients (if you use them)

```bash
npm install @hexta/push-campaigns-core          # framework-free
npm install @hexta/push-campaigns               # Angular 22 (22.2 or later)
npm install @hexta/push-campaigns-react         # React 18 or 19
```

Flutter, in your app's `pubspec.yaml`:

```yaml
dependencies:
  hexta_push:
    git:
      url: https://github.com/hextasoft/Hexta.PushCampaigns.git
      ref: v0.9.1
      path: clients/flutter/hexta_push
```

## Check it works

1. Run `dotnet build`. It should finish with no errors.
2. Run `dotnet list package --include-transitive`. You should see the `Hexta.PushCampaigns.*` packages at 0.9.1,
   with `Hexta.PushCampaigns` (the core) among the transitive ones.
3. Register a provider (see [Getting started](Getting-Started)) and start the app. If it starts without an options
   error, the packages are wired.

## Common problems

| Message or symptom | What to do |
|---|---|
| `'PushCampaignsBuilder' does not contain a definition for 'AddFirebase'` (or `AddWebPush`, `AddCampaigns`, …) | Add the package that holds that method (table in step 1). |
| `No push provider is registered. Add one after AddPushCampaigns(), for example .AddFirebase(...).` | Add and register a provider package. |
| Picture uploads fail on Linux, with an error that the native `libSkiaSharp` library could not be loaded | Add `SkiaSharp.NativeAssets.Linux.NoDependencies` (step 4). |
| NuGet reports a version conflict for `Microsoft.EntityFrameworkCore.*` | Put your EF Core packages on the version in step 3. |

## Next

- [Sending notifications](Sending-Notifications) — the core API.
- [Firebase setup](Firebase-Setup) or [Web Push setup](Web-Push-Setup).
