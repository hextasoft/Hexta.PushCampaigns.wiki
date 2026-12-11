# Audiences

## What you'll do

You will tell the campaign engine who your users are. You write one small class, the **audience source**, that
returns people with a few facts about each (state, plan, last active…). You add **dimensions** in configuration so
the editor can pick people by those facts. Then your apps and browsers register their **devices**, and people choose
whether they want offers (**preferences**). Devices and preferences are stored by the package; your class only reads
your own data.

## Before you start

- Campaigns are set up as in [Campaigns](Campaigns) steps 1 to 4.
- You know which facts you want to target by. Keep them few: each one becomes a choice in the editor.

## How people are chosen

For each campaign (and each audience count) the engine does this:

1. Reads people from your audience source.
2. For a tenant sender, drops anyone whose `TenantId` is not the sender's. This happens whatever your source returns.
3. Keeps people whose facts match every condition.
4. For each person, in this order: said no to offers → skipped `optedOut`; the sender needs a yes and they never gave
   one → `notOptedIn`; no active device of a kind the campaign reaches → `noDevice`; devices, but none in a language a
   Language condition allows → `noLanguage`; at the weekly cap → `weeklyCap`; at the tenant's own cap → `tenantCap`.
5. Everyone left is sent to (or held until their quiet hours end).

The count in the editor and the real send use the same planning, so "about N people" is what a send would reach at
that moment.

## Steps

1. **Implement `IPushAudienceSource`.** Return the people the sender may reach, already narrowed by your own rules
   (not deleted, the right shop). Facts are strings; dates in ISO 8601 (`2027-01-10`).

   ```csharp
   using System.Globalization;
   using System.Runtime.CompilerServices;
   using Hexta.PushCampaigns.Campaigns;
   using Microsoft.EntityFrameworkCore;

   public sealed class ShopAudience(ShopDbContext db) : IPushAudienceSource
   {
       public async IAsyncEnumerable<PushRecipient> GetRecipientsAsync(
           PushSender sender, [EnumeratorCancellation] CancellationToken cancellationToken)
       {
           var customers = db.Customers.AsNoTracking().Where(x => !x.IsDeleted);
           if (sender.Kind == PushSenderKind.Tenant)
           {
               customers = customers.Where(x => x.ShopId == sender.TenantId);
           }

           await foreach (var customer in customers.AsAsyncEnumerable().WithCancellation(cancellationToken))
           {
               yield return new PushRecipient(
                   RecipientId: customer.Id.ToString(CultureInfo.InvariantCulture),
                   TenantId: customer.ShopId,
                   Language: customer.Language,
                   Facts: new Dictionary<string, string?>
                   {
                       ["firstName"] = customer.FirstName,
                       ["state"] = customer.State,
                       ["plan"] = customer.Plan,
                       ["lastActive"] = customer.LastActiveUtc.ToString("yyyy-MM-dd", CultureInfo.InvariantCulture),
                   },
                   TimeZone: customer.TimeZone);
           }
       }

       public Task<IReadOnlyList<PushOption>> GetOptionsAsync(
           string dimensionKey, PushSender sender, CancellationToken cancellationToken) =>
           Task.FromResult<IReadOnlyList<PushOption>>(dimensionKey == "plan"
               ? [new("free", "Free"), new("silver", "Silver"), new("gold", "Gold")]
               : []);

       public async Task<IReadOnlyDictionary<string, string>> GetDisplayNamesAsync(
           PushSender sender, IReadOnlyCollection<string> recipientIds, CancellationToken cancellationToken)
       {
           var ids = recipientIds.Select(x => int.TryParse(x, out var id) ? id : 0).ToList();
           return await db.Customers.AsNoTracking()
               .Where(x => ids.Contains(x.Id))
               .ToDictionaryAsync(x => x.Id.ToString(CultureInfo.InvariantCulture), x => x.FirstName, cancellationToken);
       }
   }
   ```

   | Member | Required | What it does |
   |---|---|---|
   | `GetRecipientsAsync(sender, ct)` | Yes | Everyone the sender may reach. |
   | `GetRecipientsAsync(sender, hint, ct)` | No | The same, with the campaign's conditions and device kinds as a hint, so you can filter in your database. The default ignores the hint. |
   | `GetOptionsAsync(dimensionKey, sender, ct)` | Yes | Values for dimensions whose options are `"FromProduct"`. |
   | `GetDisplayNamesAsync(sender, ids, ct)` | No | Names shown in the delivery report and CSV. The default shows the recipient ids. |

   `PushRecipient` fields: `RecipientId` (your id for the person, unique in its scope, at most 200 characters in the
   database store), `TenantId`, `Language` (a BCP 47 tag or null), `Facts`, and `TimeZone` (an IANA id or null).
   The source is registered **scoped**, so it can use your `DbContext`.

2. **Register it**: `.AddAudienceSource<ShopAudience>()` (see [Campaigns](Campaigns) step 7).

3. **Add dimensions** to `PushCampaigns:Campaigns:Dimensions`. The `Key` is the fact key:

   ```json
   "Dimensions": [
     { "Key": "state", "Label": "States", "Type": "MultiSelect", "Options": "IndianStates", "Senders": [ "Platform" ] },
     { "Key": "plan", "Label": "Plan", "Type": "MultiSelect", "Options": "FromProduct", "Senders": [ "Platform" ] },
     { "Key": "lastActive", "Label": "Last active", "Type": "DaysAgo" },
     { "Key": "language", "Label": "Language", "Type": "Language" },
     { "Key": "device", "Label": "Device", "Type": "Device" }
   ]
   ```

   | Type | Options | HTTP operators | Matches |
   |---|---|---|---|
   | `MultiSelect` | A list, `"IndianStates"` or `"FromProduct"` | `in`, `notIn` | The fact is one of the values (`notIn`: is not, including people with no value). Case is ignored. |
   | `Choice` | The same | `eq` (or `in`) with exactly one value | The fact equals the value. |
   | `DaysAgo` | None | `withinDays`, `olderThanDays` with `days` 1 to 3,650 | A date fact within (or not within) the last N days. No date counts as "not within". |
   | `Language` | None (the configured languages) | `in` | The language the person would get the campaign in. At most one per configuration. |
   | `Device` | None (the sender's device kinds) | `in` | Limits which devices are sent to. At most one per configuration. |

   `"Options": "IndianStates"` offers Indian states and union territories by GST state code (for example `27`
   Maharashtra, `29` Karnataka, `33` Tamil Nadu). `"Senders"` limits a dimension to `Platform` or `Tenant`; leave it
   out for both. All of a campaign's conditions must match; values in one condition are alternatives.

4. **(Optional) Use the hint** for large audiences, so your database does the first filter. The engine still checks
   every condition, so you must return everyone who **could** match, never fewer:

   ```csharp
   public async IAsyncEnumerable<PushRecipient> GetRecipientsAsync(
       PushSender sender, PushAudienceHint hint, [EnumeratorCancellation] CancellationToken cancellationToken)
   {
       var customers = db.Customers.AsNoTracking().Where(x => !x.IsDeleted);

       // Only a hint: narrow by "state in ..." when the campaign has it. Never return fewer people than could match.
       var state = hint.Conditions.FirstOrDefault(x => x.DimensionKey == "state" && !x.Exclude);
       if (state is not null)
       {
           var states = state.Values.ToList();
           customers = customers.Where(x => states.Contains(x.State));
       }

       // ... yield return new PushRecipient(...) as in step 1
   }
   ```

5. **Register devices from your apps.** A signed-in app or browser calls `PUT {prefix}/devices`:

   ```json
   { "token": "<FCM registration token>", "platform": "android", "language": "hi-IN", "timeZone": "Asia/Kolkata" }
   ```

   A browser sends its Web Push subscription instead of a token:

   ```json
   { "platform": "browser", "language": "en-IN", "timeZone": "Asia/Kolkata",
     "subscription": { "endpoint": "https://fcm.googleapis.com/fcm/send/…", "p256dh": "…", "auth": "…" } }
   ```

   - `platform` is `android`, `ios` or `browser`.
   - A field you **leave out** keeps what is stored; a field sent as `null` or `""` clears it.
   - A time zone the server doesn't know is ignored (the stored one stays).
   - Registering again makes the device active again, even one the push service said was gone, and moves it to the
     signed-in person.
   - Browser subscriptions are stored in one canonical form (`PushDeviceTokens.Normalize`), so the same browser is
     one device whether it arrives as `subscription` or as its own `JSON.stringify(subscription)` in `token`.
   - `DELETE {prefix}/devices` with `{ "token" }` or `{ "subscription" }` forgets the caller's own device (sign-out).

   The client packages do this for you: [Core client](Core-Client), [Angular](Angular), [React](React),
   [Flutter](Flutter).

6. **(Optional) Copy devices from an older table.** If your app already stored push tokens, copy them once with
   `IPushAudienceRegistry.ImportDeviceAsync`. It adds only tokens it doesn't know, never brings back a device the push
   service said is gone, never moves a device to another person and never changes a known device's language or time
   zone. It is safe to run again and on several servers.

   ```csharp
   await using var scope = services.CreateAsyncScope();
   var db = scope.ServiceProvider.GetRequiredService<ShopDbContext>();
   var registry = scope.ServiceProvider.GetRequiredService<IPushAudienceRegistry>();

   var added = 0;
   var oldDevices = await db.OldDevices.AsNoTracking().ToListAsync(cancellationToken);
   foreach (var device in oldDevices)
   {
       var kind = device.Platform switch
       {
           "android" => PushDeviceKind.Android,
           "ios" => PushDeviceKind.Ios,
           _ => PushDeviceKind.Browser,
       };

       if (await registry.ImportDeviceAsync(
               AudienceScope.Users,
               device.CustomerId.ToString(CultureInfo.InvariantCulture),
               device.Token,
               kind,
               device.Language,
               timeZone: null,
               cancellationToken))
       {
           added++;
       }
   }
   ```

   Use `AudienceScope.CustomersOf(shopId)` for a tenant's customers. The recipient id must be the same id your
   audience source returns.

7. **Let people opt out.** `GET {prefix}/preferences` returns `{ "offers": true, "language": null, "timeZone": null }`.
   `PUT {prefix}/preferences` changes only the fields sent: `{ "offers": false }` turns offers off,
   `{ "language": "hi" }` picks a language (must be a configured one), `{ "timeZone": "Asia/Dubai" }` sets the clock
   for quiet hours, `null` clears. From C#:

   ```csharp
   await registry.SetPreferenceAsync(
       new PushPreference(AudienceScope.Users, "42", OffersEnabled: false, Language: null), cancellationToken);
   ```

   `OffersEnabled` is `true` (yes), `false` (no: never sent a campaign) or `null` (not chosen). With
   `RequireOptIn: true` (the tenant default) only people with `true` get campaigns; otherwise everyone except `false`.

## Device health

After each send the store keeps devices healthy on its own:

- A token the push service says is not registered (app removed, token replaced) is marked **inactive**: kept, never
  sent to, until the device registers again.
- A lasting error adds one to the device's failure count; passing errors (rate limits, outages, timeouts) don't.
- A success resets the count.

## Worked example: counting before you send

Example Shop has 5,000 customers in Maharashtra and Karnataka. 300 said no to offers, 200 have no device, and 150
already had two campaigns this week (`WeeklyCap: 2`). The editor calls `POST {prefix}/audience/count`:

```json
{ "conditions": [ { "key": "state", "op": "in", "values": [ "27", "29" ] } ], "devices": [ "android", "ios" ] }
```

and gets about:

```json
{ "people": 4350, "devices": 4900, "skippedOptedOut": 300, "skippedCap": 150 }
```

People without a device are not in `people` and have no counter of their own here; they show as `noDevice` in the
[delivery report](Delivery-Reports). `devices` can be higher than `people` because one person can have a phone and a
tablet.

## Check it works

1. Register a device with `PUT /devices` as a signed-in user. You get **204**.
2. `POST /audience/count` with no conditions shows at least 1 person.
3. `PUT /preferences` with `{ "offers": false }`, count again: the person moves to `skippedOptedOut`.

## Common problems

| Message or symptom | Cause and fix |
|---|---|
| Start-up: `Dimension "plan" needs Options: a list of values, "IndianStates" or "FromProduct".` | MultiSelect and Choice need options. |
| Start-up: `Dimension "lastActive" is of type DaysAgo, which takes no Options.` | Remove `Options` from DaysAgo, Language and Device dimensions. |
| Start-up: `Only one dimension of type Language is allowed.` | Keep one Language and one Device dimension. |
| 400 `"state" is not a configured audience choice.` | The condition's key is not in `Dimensions`. |
| 400 `"States" is not available to Tenant campaigns.` | The dimension's `Senders` leaves out this kind of sender. |
| 400 `"99" is not one of the values of "States".` | Values must be in the configured list or built-in set. |
| 400 `"Last active" can't be used as "not in"; only lists of values can.` | `notIn` works only on MultiSelect. |
| 400 `"Last active" needs a number of days from 1 to 3650.` | Send `days`. |
| 400 `The platform must be android, ios or browser.` | Fix `platform` in `PUT /devices`. |
| 400 `A browser subscription needs an https endpoint, p256dh and auth.` | Send the whole subscription. |
| 400 `"fr" is not one of the configured languages.` | Preference languages must be configured ones. |
| 403 `You can't receive campaigns.` | Your resolver's `GetAudienceMemberAsync` returned `null`. |
| Everyone is skipped `noDevice` | The recipient ids your source returns differ from the ids devices were registered with. |
| A tenant reaches nobody | Recipients' `TenantId` must equal the sender's tenant id exactly. |

## Next

- [Languages, time zones and quiet hours](Languages-Time-Zones-and-Quiet-Hours)
- [Delivery reports](Delivery-Reports)
- [Campaigns](Campaigns) and [HTTP API](HTTP-API)
