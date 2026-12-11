# Hexta.PushCampaigns

Hexta.PushCampaigns is an open-source .NET library (MIT licence) for sending push notifications. It sends to phones
through Firebase Cloud Messaging and to browsers through Web Push, with one API, one result type and built-in retry.
On top of that it can run whole push **campaigns**: text in several languages, audiences, scheduling with quiet hours
on each person's own clock, weekly caps, opt-out, pictures and delivery reports. Ready-made campaign pages exist for
Angular and React, and a client for Flutter apps.

> Version **0.9.1**. The packages are on nuget.org and npm. The API may still change before 1.0.

## Who it is for

- .NET developers who want to send a push from their ASP.NET Core app or worker, without learning each push
  service's own API.
- Teams who want marketing or reminder campaigns inside their own product, with their own users and database, instead
  of a separate paid push service.
- People new to push notifications: the wiki explains each step from zero.

You need .NET 8, .NET 10 or .NET 11.

## Start here

Read the pages in this order. Part 1 sets up your server. Part 2 connects your apps to it.

### Part 1: the server (API)

1. [Getting started](Getting-Started) — run the sample in 5 minutes, then set up the API in your own app.
2. [Installation](Installation) — which packages you need.
3. [Firebase setup](Firebase-Setup) (phones) and/or [Web Push setup](Web-Push-Setup) (browsers).
4. [Campaigns](Campaigns) — campaigns, audiences and scheduling.
5. [Pictures](Pictures) — where campaign pictures are kept and how they are resized.
6. [Going to production](Going-to-Production) — secrets, keys and picture storage for a live site.

### Part 2: your apps (clients)

1. [Core client](Core-Client) — the framework-free TypeScript package all web clients build on.
2. [Angular](Angular) — the campaign pages for Angular.
3. [React](React) — the campaign pages for React.
4. [Flutter](Flutter) — the phone side: registration, pictures, "delivered" and "opened" reports.
5. [iPhone setup](iPhone-Setup) — the extra steps Apple needs.

## All pages

| Page | What it covers |
|---|---|
| [Home](Home) | This page |
| [Getting started](Getting-Started) | Run the campaigns sample, send one push, set up the API in your own app |
| [Installation](Installation) | Which packages to install for which need, target frameworks |
| [Sending notifications](Sending-Notifications) | The core API: notifications, targets, results, errors, retries, several providers |
| [Firebase setup](Firebase-Setup) | A Firebase project, a service-account key, and how the library reads it |
| [Web Push setup](Web-Push-Setup) | VAPID keys, configuration and the browser side |
| [Campaigns](Campaigns) | Campaigns from start to finish |
| [Audiences](Audiences) | Telling the library who your users are, and choosing who gets a campaign |
| [Configuration reference](Configuration-Reference) | Every setting, with its default |
| [Languages, time zones and quiet hours](Languages-Time-Zones-and-Quiet-Hours) | Text per language and sending on each person's clock |
| [Delivery reports](Delivery-Reports) | Sent, delivered and opened counts, and the CSV download |
| [Pictures](Pictures) | Picture storage, resizing and the rules a picture must meet |
| [HTTP API](HTTP-API) | The endpoints the campaign pages, apps and browsers call |
| [Core client](Core-Client) | `@hexta/push-campaigns-core`: fetch client, editor logic, Web Push subscribe helper |
| [Angular](Angular) | `@hexta/push-campaigns`: campaign pages for Angular |
| [React](React) | `@hexta/push-campaigns-react`: campaign pages for React 18 and 19 |
| [Flutter](Flutter) | `hexta_push`: the client for Flutter apps |
| [iPhone setup](iPhone-Setup) | APNs and the extra steps for iPhones |
| [Going to production](Going-to-Production) | What to set before real people get pushes |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | Common errors and how to fix them |

## Packages

### .NET (nuget.org)

| Package | What it is |
|---|---|
| [Hexta.PushCampaigns](https://www.nuget.org/packages/Hexta.PushCampaigns) | The core: notification model, targets, results, validation, retry |
| [Hexta.PushCampaigns.Firebase](https://www.nuget.org/packages/Hexta.PushCampaigns.Firebase) | Firebase Cloud Messaging provider (phones) |
| [Hexta.PushCampaigns.WebPush](https://www.nuget.org/packages/Hexta.PushCampaigns.WebPush) | Web Push provider (browsers, no Firebase needed) |
| [Hexta.PushCampaigns.Campaigns](https://www.nuget.org/packages/Hexta.PushCampaigns.Campaigns) | The campaign engine |
| [Hexta.PushCampaigns.EntityFrameworkCore](https://www.nuget.org/packages/Hexta.PushCampaigns.EntityFrameworkCore) | Keeps campaigns, devices and results in your own database |
| [Hexta.PushCampaigns.AspNetCore](https://www.nuget.org/packages/Hexta.PushCampaigns.AspNetCore) | HTTP endpoints and a background sender |
| [Hexta.PushCampaigns.Images.SkiaSharp](https://www.nuget.org/packages/Hexta.PushCampaigns.Images.SkiaSharp) | Optional: resizes uploaded pictures to 1024 × 512 JPEG |

### Web (npm)

| Package | What it is |
|---|---|
| [@hexta/push-campaigns-core](https://www.npmjs.com/package/@hexta/push-campaigns-core) | Framework-free TypeScript: HTTP client, editor logic, Web Push subscribe helper |
| [@hexta/push-campaigns](https://www.npmjs.com/package/@hexta/push-campaigns) | Campaign pages for Angular |
| [@hexta/push-campaigns-react](https://www.npmjs.com/package/@hexta/push-campaigns-react) | Campaign pages for React |

### Flutter (git)

`hexta_push` is installed from the repository at tag `v0.9.1`, folder `clients/flutter/hexta_push`. See
[Flutter](Flutter).

## Help

- Source: https://github.com/hextasoft/Hexta.PushCampaigns
- Questions and bugs: [open an issue](https://github.com/hextasoft/Hexta.PushCampaigns/issues), or email
  support@hextasoft.com.
- Security problems: email support@hextasoft.com privately, not in a public issue.
