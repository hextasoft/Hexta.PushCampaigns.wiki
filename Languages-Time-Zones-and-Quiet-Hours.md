# Languages, time zones and quiet hours

## What you'll do

You will set which languages campaigns can be written in, how each person's language is picked, how
`{FirstName}` and other words are filled in, and when pushes may arrive. Quiet hours and the weekly cap work on each
person's own clock and count, so a person in Dubai and a person in London are each treated by their own time. The
example is an **Example Shop** writing a weekend offer in English and Hindi.

## Before you start

- Campaigns are set up as in [Campaigns](Campaigns).
- Your [audience source](Audiences) returns `Language` and, if you know it, `TimeZone` for each person.

## Steps

1. **List your languages.** Codes are BCP 47 tags: `en`, `hi`, `ta`, `ar`, `zh-Hans`, `pt-BR`, `es-419`. Any language
   in the world fits; tags are checked by their form, not against a list. `Name` is shown in the editor, written in
   the language itself.

   ```json
   "DefaultLanguage": "en",
   "Languages": [
     { "Code": "en", "Name": "English" },
     { "Code": "hi", "Name": "हिन्दी" },
     { "Code": "ar", "Name": "العربية" }
   ]
   ```

   With no `Languages` at all, English (`en`) is the only language. `DefaultLanguage` must be one of the list.

2. **Write every campaign in the default language** at least. Other languages are optional per campaign.

3. **(Optional) Set the text direction.** Right to left is worked out from the code: Arabic, Persian, Hebrew, Urdu,
   Pashto, Sindhi, Uyghur, Yiddish, Dhivehi, Central Kurdish, and any tag with a right-to-left script such as
   `ku-Arab`. To override, add `"Direction": "Ltr"` or `"Rtl"`. The editor gets it from `GET /config`
   (`"direction": "rtl"`) and lays out the text boxes to match.

4. **Set the text limits** if the defaults don't suit you: `Text:TitleMax` (10 to 200, default 65) and
   `Text:BodyMax` (20 to 1,000, default 240). Limits count characters **as people see them**: a Hindi or Tamil letter
   with its vowel signs, or an emoji with a skin tone, counts once. There are no separate limits per script; the same
   two numbers apply to every language. The limit is checked on the text as written, before `{FirstName}` is filled
   in, so keep a little room.

5. **Add personalisation words.** Without any configuration, `{FirstName}` is filled from the fact `firstName`, and
   becomes "there" when a person has none. To change it or add words:

   ```json
   "Personalisation": [
     { "Token": "FirstName", "Fact": "firstName", "Fallback": "there", "Fallbacks": { "hi": "दोस्त" } },
     { "Token": "City", "Fact": "city", "Fallback": "your city" }
   ]
   ```

   - `Token` is letters and digits. In text it is written in braces; case doesn't matter (`{firstname}` works).
   - `Fact` is the key in your recipient's `Facts`.
   - `Fallback` is used when the person has no value; `Fallbacks` gives one per language (matched like people's
     languages, so `hi-IN` uses `hi`).
   - A word in braces that is not configured is refused when the campaign is saved.
   - Test sends use the fallback, because facts are read only when a campaign is planned.
   - Listing `Personalisation` replaces the default: include `FirstName` if you still want it.

6. **Set the default time zone and quiet hours.**

   ```json
   "TimeZone": "Asia/Kolkata",
   "QuietHours": { "From": "21:00", "To": "09:00" }
   ```

   `TimeZone` is an IANA id (or a Windows id) the server knows. `QuietHours` is `HH:mm` on a 24-hour clock; the
   window may cross midnight; the start is inside the window and the end is not (21:00 waits, 09:00 goes). Set both
   to empty strings for no quiet hours.

7. **Set the weekly cap.** `WeeklyCap` (1 to 50, default 2) is the most campaign pushes one person gets in 7 days.
   For tenant senders, `Senders:Tenant:WeeklyCapPerTenant` (1 to 50, default 3; leave it out for none) also limits
   pushes from any one business.

## How a person's language is picked

For each of a person's devices, the first of these that matches a configured language wins:

1. The language the person chose (`PUT /preferences`, `{ "language": "hi" }`).
2. The language your audience source gives (`PushRecipient.Language`).
3. The device or browser language from `PUT /devices`.
4. `DefaultLanguage`.

Each is matched by the exact tag first, then shorter forms, ignoring case: `pt-BR` matches `pt-BR`, then `pt`;
`zh-Hans-CN` matches `zh-Hans`, then `zh`; a device's `hi_IN` is read as `hi-IN`. So with `es-419` configured, `es-MX`
does **not** match it (it would match `es` if you added that).

If the campaign has no text in the picked language, the person gets the default language's text. They are not
skipped for it. A person who chose no language and has a Hindi phone and an English browser gets each device in its
own language.

## How time zones and quiet hours work

A person's clock is the first time zone the server knows from:

1. Their preference (`PUT /preferences`, `{ "timeZone": "Asia/Dubai" }`).
2. Your audience source (`PushRecipient.TimeZone`).
3. Their devices (`timeZone` in `PUT /devices`).
4. The configured `TimeZone`.

Unknown ids are skipped. A preference with an unknown time zone is refused (400).

When a campaign is due, the dispatcher sends to everyone **outside** their quiet hours. People inside are **held,
not dropped**. The campaign goes back to `scheduled` with `notBeforeUtc` set to the earliest moment one of their
windows ends, and the dispatcher picks it up again then (within `Dispatcher:IntervalSeconds`). This repeats until
everyone has a result; then the campaign is `sent`. The delivery report shows `"state": "waiting"` and `nextAtUtc`
meanwhile. Held people are planned again on the next run, so an opt-out or a reached cap in between is respected.

Scheduling itself never moves your time. A campaign scheduled for 22:00 India time is due at 22:00; people in India
then wait until 09:00.

Test sends ignore quiet hours. There is no "send now anyway" switch for campaigns.

## How the weekly cap counts

- Only pushes that were **sent** count. Skipped and failed ones don't, and test sends never do.
- The window is the last 7 days. A send exactly 7 days ago still counts.
- Your app's users and businesses' customers are counted apart, even when the ids are the same.
- A customer's count covers every business; `WeeklyCapPerTenant` then limits each business on top.
- People at the cap are skipped with `weeklyCap` or `tenantCap` and are not tried again for that campaign.

## Worked example: a weekend offer across time zones

Example Shop's configuration is as in steps 1 to 6 (English, Hindi, Arabic; 21:00–09:00; India default). The
campaign:

| Language | Title | Body |
|---|---|---|
| `en` | `Hi {FirstName}, weekend offer!` | `20% off all orders this Saturday and Sunday.` |
| `hi` | `नमस्ते {FirstName}, वीकेंड ऑफ़र!` | `इस शनिवार और रविवार सभी ऑर्डर पर 20% छूट।` |

Four customers:

| Customer | Facts | Language source | Clock |
|---|---|---|---|
| Asha | firstName `Asha` | phone set to `hi-IN` | `Asia/Kolkata` (from her device) |
| Omar | no first name | chose `ar` | `Asia/Dubai` |
| Ben | firstName `Ben` | source says `en-GB` | `Europe/London` |
| Rosa | firstName `Rosa` | browser `es-ES` | preference `America/New_York` |

What they get:

- Asha: `नमस्ते Asha, वीकेंड ऑफ़र!` (`hi-IN` → `hi`).
- Omar: Arabic is configured but the campaign has no Arabic text, so English: `Hi there, weekend offer!`.
- Ben: `en-GB` → `en`: `Hi Ben, weekend offer!`.
- Rosa: Spanish is not configured, so the default, English: `Hi Rosa, weekend offer!`.

The campaign is scheduled for "now" at 07:00 India time on Saturday 16 January 2027:

| Time (India) | Asha (India) | Omar (Dubai) | Ben (London) | Rosa (New York) |
|---|---|---|---|---|
| 07:00 | 07:00, waits | 05:30, waits | 01:30, waits | 20:30 Friday, **sent** |
| 09:00 | 09:00, **sent** | 07:30, waits | 03:30, waits | |
| 10:30 | | 09:00, **sent** | 05:00, waits | |
| 14:30 | | | 09:00, **sent** | |

After the first run the report shows `state: waiting`, `nextAtUtc: 2027-01-16T03:30:00Z` (09:00 India). After the
last run the campaign is `sent`. In the report, sends are counted by day in the default time zone and by hour in UTC.

## Check it works

1. `GET /config` lists your languages, each with `direction`, and `quietHours`.
2. Save a campaign with `{Name}` in the title: you get 400 naming the allowed words.
3. Send a test to yourself: `{FirstName}` shows its fallback.
4. Schedule a campaign inside quiet hours: the report shows `"state": "waiting"` and `nextAtUtc`.

## Common problems

| Message | Cause and fix |
|---|---|
| `Language code "en_US" is not a BCP 47 language tag (for example "en", "ta", "zh-Hans", "pt-BR", "es-419").` | Use a hyphen: `en-US`. |
| `DefaultLanguage "fr" is not one of Languages.` | Add it to `Languages` or change the default. |
| `Language "hi" is listed more than once.` | Remove the duplicate. |
| `TimeZone "IST" is not a time zone this machine knows (use an id such as "Asia/Kolkata").` | Use an IANA id. On Linux containers, make sure time zone data is installed. |
| `QuietHours needs both From and To, or neither (no quiet hours).` | Set both, or clear both. |
| `QuietHours From and To are the same time. Leave both empty for no quiet hours.` | Pick different times. |
| `WeeklyCap must be between 1 and 50 (was 0).` | Caps can't be turned off; use 50 for the most. |
| `Every Personalisation entry needs a Token (letters and digits), a Fact and a Fallback (may be empty); Fallbacks are keyed by language tags.` | Fix the entry. |
| 400 `The text in "en" has "{Name}", which is not a personalisation word ({FirstName}).` | Configure the word, or remove the braces. |
| 400 `The title in "hi" is longer than 65 characters.` | Shorten it, or raise `Text:TitleMax`. |
| 400 `"Asia/Mumbai" is not a time zone (use an IANA id such as "Asia/Dubai").` | A preference time zone must be known to the server. |

## Next

- [Delivery reports](Delivery-Reports)
- [Audiences](Audiences)
- [Configuration reference](Configuration-Reference)
