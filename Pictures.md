# Pictures

**What you'll do:** let campaign editors add a picture to a campaign, keep the uploaded files somewhere phones and
browsers can download them, and check that a real push shows the picture. You will pick a picture store, register
it, optionally turn on automatic resizing, set the size limits, make the picture addresses reachable from the
internet, and send one test push.

Pictures are optional. A campaign without one works the same way. If you never register a picture store, editors can
still paste an https address of a picture that is already online.

## Before you start

- Campaigns already work in your app: `AddCampaigns(...)`, `AddCampaignEndpoints<...>()` and `MapPushCampaigns(...)`
  are in place (see [Getting Started](Getting-Started) and [HTTP API](HTTP-API)).
- You know where the files will live: a folder on your server, S3 / MinIO / Cloudflare R2, Azure Blob Storage, or
  something else.
- You have an **https** address that serves those files. Phones download pictures themselves, with no sign-in,
  cookies or headers.

## Configure pictures on the server

### 1. Choose a store

| Your storage | Use |
|---|---|
| A folder on one server (or a disk shared by all servers) | The built-in `AddLocalFolderImageStore(folder, publicBaseUrl)` |
| Amazon S3, MinIO, Cloudflare R2 or any S3-compatible storage | The [S3 example](#example-s3-minio-r2) below, registered with `AddImageStore<S3PushImageStore>()` |
| Azure Blob Storage | The [Azure example](#example-azure-blob-storage) below, registered with `AddImageStore<AzureBlobPushImageStore>()` |
| Anything else (Google Cloud Storage, a database, ...) | Your own class that implements `IPushImageStore` ([below](#your-own-store)) |

`AddInMemoryImageStore(baseUrl)` also exists. It is for tests and samples only: nothing serves the files, so phones
can't download them.

### 2. Register the store

Add one line to your `AddPushCampaigns()` chain. For a server folder:

```csharp
builder.Services.AddPushCampaigns()
    // ... your provider, AddCampaigns, AddAudienceSource, store, AddCampaignEndpoints ...
    .AddLocalFolderImageStore("/var/app/push-pictures", new Uri("https://example.com/push-pictures/"));
```

- The folder is created if it is missing.
- The address must be **https**. Anything else stops start-up with `Pictures must be served over https.`
- The package does not serve the folder. Serve it yourself at that address, for example with static files:

```csharp
app.UseStaticFiles(new StaticFileOptions
{
    FileProvider = new PhysicalFileProvider("/var/app/push-pictures"),
    RequestPath = "/push-pictures",
});
```

For your own class (S3, Azure, ...) use `.AddImageStore<YourStore>()` instead. It is registered as a singleton.

Once a store is registered, `GET /config` answers `"upload": true`, which tells the editor pages that uploads work.

### 3. Optional: resize every upload with SkiaSharp

Without a processor, uploads are only **checked**. With the `Hexta.PushCampaigns.Images.SkiaSharp` package, every
upload is **turned into a 1024 × 512 JPEG** first, so editors can drop in any photo.

1. Add the package:

   ```bash
   dotnet add package Hexta.PushCampaigns.Images.SkiaSharp
   ```

2. On Linux (including most Docker images), also add the native library. Windows and macOS get theirs with SkiaSharp.

   ```bash
   dotnet add package SkiaSharp.NativeAssets.Linux.NoDependencies
   ```

3. Register it in the same chain:

   ```csharp
   using Hexta.PushCampaigns.Images.SkiaSharp;

   builder.Services.AddPushCampaigns()
       // ...
       .AddLocalFolderImageStore("/var/app/push-pictures", new Uri("https://example.com/push-pictures/"))
       .AddSkiaSharpImageProcessor();
   ```

What the processor does, in order:

1. Turns the picture upright using its EXIF orientation (photos from phones are often stored sideways).
2. Scales it to fill `TargetWidth` × `TargetHeight` (1024 × 512 by default) and crops the centre.
3. Puts transparent parts on white (JPEG has no transparency).
4. Saves it as JPEG at `JpegQuality` (82). If the file is bigger than `MaxBytes`, it tries again 5 lower each time,
   down to `MinJpegQuality` (60).
5. If it still doesn't fit, the upload is refused with
   `The picture is still larger than 1024 KB at the lowest quality; use a simpler picture.`

With the processor, `GET /config` answers `"processed": true`, and uploads may be up to `MaxUploadBytes` (10 MiB).

### 4. Set the limits in appsettings.json

Every value has a default; set only what you want to change. They live under `PushCampaigns:Campaigns:Image`:

```json
{
  "PushCampaigns": {
    "Campaigns": {
      "Image": {
        "MaxBytes": 1048576,
        "AspectRatio": "2:1",
        "EnforceAspectRatio": false,
        "MinWidth": 300,
        "MaxWidth": 2048,
        "MaxHeight": 2048,
        "TargetWidth": 1024,
        "TargetHeight": 512,
        "JpegQuality": 82,
        "MinJpegQuality": 60,
        "MaxUploadBytes": 10485760
      }
    }
  }
}
```

| Setting | Default | Allowed | What it does |
|---|---|---|---|
| `MaxBytes` | 1,048,576 (1 MiB) | 1 KiB – 5 MiB | Largest stored picture. Without a processor, also the largest upload |
| `AspectRatio` | `"2:1"` | `"W:H"` | The shape the editor asks for |
| `EnforceAspectRatio` | `false` | | `true` refuses other shapes (more than 5% off); `false` accepts them with a warning |
| `MinWidth` | 300 | 1 – 4,096 | Narrowest upload (no processor) |
| `MaxWidth` | 2,048 | 100 – 8,192 | Widest upload (no processor) |
| `MaxHeight` | 2,048 | 100 – 8,192 | Tallest upload (no processor) |
| `TargetWidth` | 1,024 | 100 – 4,096 | Exact width the processor makes; the editor's recommended width |
| `TargetHeight` | 512 | 50 – 4,096 | Exact height the processor makes |
| `JpegQuality` | 82 | 30 – 100 | Processor's first JPEG quality |
| `MinJpegQuality` | 60 | 10 – `JpegQuality` | Processor's lowest JPEG quality |
| `MaxUploadBytes` | 10,485,760 (10 MiB) | 1 KiB – 25 MiB | Largest upload **when a processor is registered** |

A value outside its range stops start-up with a message such as `Image.MaxBytes must be between 1024 and 5242880 (was 0).`

Keep `MaxBytes` at 1 MiB or below unless you have changed the apps too: the iPhone extension and the Flutter package
download at most 1 MB by default.

### 5. Make the addresses reachable

Phones download the picture from the address the store gives, **without signing in**. Do one of these:

- **Public folder:** make only the picture folder publicly readable (an S3 or MinIO bucket policy on that prefix, an
  Azure container used only for pictures with anonymous *blob* read access, or a CDN in front). Keep everything else
  private.
- **Signed addresses:** keep the storage private and return a pre-signed URL (S3) or SAS (Azure) from `GetUrlAsync`,
  valid for about 7 days. A fresh one is made every time a campaign goes out.

If a firewall, CDN or WAF only lets listed paths through, add the picture folder to its list.

### 6. Test with one real push

1. Open the campaign editor, add a picture and save the draft.
2. Send a test to yourself (the editor's test button, or `POST /campaigns/{id}/test` with no body). It goes to every
   device registered to you: sign in on an Android phone, an iPhone and a browser first.
3. Check the picture shows on each one.

This matters because a picture that can't be downloaded doesn't cause an error anywhere: the push simply arrives
without it.

## Check it works

- `GET /config` shows `"upload": true` (and `"processed": true` if you added SkiaSharp).
- `POST /images` answers **201** with a `key` and a `url`.
- Open that `url` in a private browser window: you should see the picture.
- Open the same address with a made-up file name. You should get **404 Not Found**. **403 Forbidden** means a
  firewall, WAF or bucket policy is still blocking the folder.

## How an upload is checked

`POST /images` takes `multipart/form-data` with exactly one file in the field `file`, and an optional field `theme`
(`light`, the default, or `dark`).

1. No store registered → **501** `Picture upload is not set up. Use an https address instead.`
2. Not a form → **400** `Send the picture as multipart/form-data with one file.`
3. Bigger than the limit (`MaxBytes`, or `MaxUploadBytes` with a processor) → **413** `The picture is larger than N KB.`
4. Not exactly one file → **400** `Send exactly one picture.` An empty file → `The picture is empty.`
5. The type is read from the file's own bytes, never its name. Only JPEG, PNG and WebP pass; anything else →
   **400** `Only JPEG, PNG and WebP pictures can be used (checked from the file itself, not its name).`
6. Without a processor: the width must be `MinWidth`–`MaxWidth` and the height at most `MaxHeight`. The shape is
   compared with `AspectRatio`: a warning in `warnings`, or a 400 when `EnforceAspectRatio` is `true`.
7. With a processor: the picture is resized as described above, then checked again against `MaxBytes`.
8. The store saves it and returns a key. The key must pass `PushImageKeys.IsValid` and the address must be https,
   or the request fails with a server error.

The answer:

```json
{ "key": "campaigns/2026/12/9f0c….jpg", "url": "https://example.com/push-pictures/campaigns/2026/12/9f0c….jpg",
  "width": 1024, "height": 512, "bytes": 84213, "contentType": "image/jpeg", "theme": "light", "warnings": [] }
```

## Light, dark and per-language pictures

Each language of a campaign has its own picture fields: `imageKey` / `imageUrl` for light screens and `imageKeyDark` /
`imageUrlDark` for dark mode. When a push is built:

1. A missing dark picture falls back to the light one, and a missing light picture to the dark one.
2. A language with no picture at all uses the default language's pictures.
3. The push carries the light picture in the data key `image` and the dark one in `imageDark`. With no picture at all,
   both keys are left out.

The phone picks one: the Flutter package and the iPhone extension show `imageDark` in dark mode and `image` otherwise.

## How the address is made at send time

A campaign stores the **key**, not the address. Each time a campaign goes out (and each test send), the server asks
your store's `GetUrlAsync(key)` once per key and puts that address into the push. This is why signed addresses stay
fresh: they are made at sending time, not upload time.

You can also save a campaign with `imageUrl` set to any https address instead of a key. That address is used as it is.

A campaign that uses keys while no store is registered is refused:
`Pictures by key need a picture store, and none is set up. Use an https address instead.`

## Rules every picture store follows

- Addresses are **https**, absolute, and need no cookies or headers.
- The `Content-Type` is the picture's type (`upload.ContentType`), not `application/octet-stream`.
- Keys are unique per upload (a new GUID), at most 200 characters of letters, digits and `/ _ - .`, not starting
  with `/` and without `..` (`PushImageKeys.IsValid` checks). Never build them from campaign text.
- Pictures are kept as long as campaigns use them. The package never deletes them.

`PushImageUpload` gives you `Content`, `ContentType` (`image/jpeg`, `image/png` or `image/webp`), `Extension`
(`.jpg`, `.png`, `.webp`), `Length`, `Width`, `Height` and `Sender` (so a tenant's pictures can be kept apart).

## Example: S3, MinIO, R2

With the `AWSSDK.S3` package.

```csharp
using Amazon.S3;
using Amazon.S3.Model;
using Hexta.PushCampaigns.Campaigns;

public sealed record S3PushImageOptions(string Bucket, Uri? PublicBaseUrl); // PublicBaseUrl: https, ends with "/"

public sealed class S3PushImageStore(IAmazonS3 s3, S3PushImageOptions options) : IPushImageStore
{
    public async Task<string> SaveAsync(PushImageUpload upload, CancellationToken cancellationToken)
    {
        var now = DateTime.UtcNow;
        var key = $"push-campaigns/{now:yyyy}/{now:MM}/{Guid.NewGuid():N}{upload.Extension}";
        await s3.PutObjectAsync(new PutObjectRequest
        {
            BucketName = options.Bucket,
            Key = key,
            InputStream = upload.Content,
            ContentType = upload.ContentType,
            AutoCloseStream = false,
        }, cancellationToken);
        return key;
    }

    public Task<Uri> GetUrlAsync(string key, CancellationToken cancellationToken)
    {
        if (options.PublicBaseUrl is { } publicBaseUrl)
        {
            return Task.FromResult(new Uri(publicBaseUrl, key)); // public folder or CDN
        }

        var url = s3.GetPreSignedURL(new GetPreSignedUrlRequest // private bucket: signed for 7 days (the S3 maximum)
        {
            BucketName = options.Bucket,
            Key = key,
            Verb = HttpVerb.GET,
            Expires = DateTime.UtcNow.AddDays(7),
        });
        return Task.FromResult(new Uri(url));
    }
}
```

Register the client for your storage, then the store with `.AddImageStore<S3PushImageStore>()`:

```csharp
// Amazon S3: credentials and region from the usual AWS settings
builder.Services.AddSingleton<IAmazonS3>(new AmazonS3Client());

// MinIO
builder.Services.AddSingleton<IAmazonS3>(new AmazonS3Client(accessKey, secretKey,
    new AmazonS3Config { ServiceURL = "https://minio.example.com", ForcePathStyle = true }));

// Cloudflare R2
builder.Services.AddSingleton<IAmazonS3>(new AmazonS3Client(accessKey, secretKey,
    new AmazonS3Config { ServiceURL = "https://<account id>.r2.cloudflarestorage.com" }));

builder.Services.AddSingleton(new S3PushImageOptions("my-bucket", new Uri("https://cdn.example.com/")));
```

Pass `null` as `PublicBaseUrl` to use signed addresses on a private bucket.

> **Cloudflare R2 with a custom domain makes the whole bucket public.** Add a WAF rule that blocks every path except
> your picture folder (and any other public folders), and keep the bucket's `r2.dev` address disabled.

## Example: Azure Blob Storage

With the `Azure.Storage.Blobs` package and a container used only for campaign pictures.

```csharp
using Azure.Storage.Blobs;
using Azure.Storage.Blobs.Models;
using Azure.Storage.Sas;
using Hexta.PushCampaigns.Campaigns;

public sealed class AzureBlobPushImageStore(BlobContainerClient container) : IPushImageStore
{
    public async Task<string> SaveAsync(PushImageUpload upload, CancellationToken cancellationToken)
    {
        var now = DateTime.UtcNow;
        var key = $"push-campaigns/{now:yyyy}/{now:MM}/{Guid.NewGuid():N}{upload.Extension}";
        await container.GetBlobClient(key).UploadAsync(upload.Content, new BlobUploadOptions
        {
            HttpHeaders = new BlobHttpHeaders { ContentType = upload.ContentType },
        }, cancellationToken);
        return key;
    }

    // Anonymous blob read on the container: return container.GetBlobClient(key).Uri instead.
    // Private container (client made with the account key): a read-only SAS for 7 days.
    public Task<Uri> GetUrlAsync(string key, CancellationToken cancellationToken) =>
        Task.FromResult(container.GetBlobClient(key).GenerateSasUri(BlobSasPermissions.Read, DateTimeOffset.UtcNow.AddDays(7)));
}
```

Register a `BlobContainerClient` for that container as a singleton, then `.AddImageStore<AzureBlobPushImageStore>()`.

These examples are starting points, not part of the package. Add retries and logging as your application needs.

## Your own store

Implement two methods: `SaveAsync` keeps the picture and returns a key, `GetUrlAsync` turns a key into an https address.

```csharp
using Hexta.PushCampaigns.Campaigns;

public sealed class MyImageStore : IPushImageStore
{
    public async Task<string> SaveAsync(PushImageUpload upload, CancellationToken cancellationToken)
    {
        var now = DateTime.UtcNow;
        var key = $"push-campaigns/{now:yyyy}/{now:MM}/{Guid.NewGuid():N}{upload.Extension}";
        // Write upload.Content to your storage under the key, with upload.ContentType as its content type.
        await Task.CompletedTask;
        return key;
    }

    public Task<Uri> GetUrlAsync(string key, CancellationToken cancellationToken) =>
        Task.FromResult(new Uri(new Uri("https://cdn.example.com/"), key));
}
```

```csharp
builder.Services.AddPushCampaigns()
    // ...
    .AddImageStore<MyImageStore>();
```

## Common problems

| Problem | Why | Fix |
|---|---|---|
| Push arrives without a picture | The phone could not download it: not public, blocked by a WAF (403), too big, or a slow network | Open the address in a private window; check the 404/403 test above; keep `MaxBytes` at 1 MiB |
| Picture shows on Android but not on iPhone | The app has no Notification Service Extension, or the picture is **WebP** (the iPhone extension accepts JPEG, PNG and GIF only) | Add the extension ([iPhone Setup](iPhone-Setup)); use JPEG/PNG, or register the SkiaSharp processor so every upload becomes JPEG |
| Upload answers 501 | No picture store is registered | Step 2 above |
| Start-up fails with `Pictures must be served over https.` | The base address of the local folder store is http | Use an https address |
| A campaign stays in "sending" and the log shows `Campaign dispatcher run failed (InvalidOperationException)` | Your `GetUrlAsync` returned a non-https address or threw | Fix the store; the campaign is picked up again after its lease (`Dispatcher:LeaseSeconds`) runs out |
| Several servers, pictures sometimes missing | The local folder store writes to one server's disk | Use a shared disk or object storage |
| SkiaSharp fails on Linux with a missing native library | The Linux native package is not referenced | Add `SkiaSharp.NativeAssets.Linux.NoDependencies` |

## Next

- [Going-to-Production](Going-to-Production): the full checklist, including picture storage and firewalls.
- [HTTP-API](HTTP-API): `POST /images` and the campaign routes.
- [iPhone-Setup](iPhone-Setup): the extension that shows pictures on iPhone.
- [Troubleshooting-and-FAQ](Troubleshooting-and-FAQ)
