# Mail, calendars and contacts

Since 0.2.0 the PIM also copies to the NAS the mail, calendars and contacts of one or more **linked accounts** per person:
iCloud, Gmail, Outlook or any other IMAP server. Always read-only.

## Where they are configured

In iCloud Control (user page → Linked accounts). The dashboard writes `/config/pim-accounts.json` (mode 600):

```json
{"accounts": [{"id": "icloud", "type": "icloud", "label": "iCloud", "email": "…", "password": "<app-specific password>",
               "mail": true, "calendar": true, "contacts": true, "ics": ["https://…"], "exclude": ["Junk"]}]}
```

- iCloud and Gmail need an **app-specific password** (appleid.apple.com, myaccount.google.com), not the account password.
- Since 2024 Outlook.com requires OAuth: with a password alone sign-in is refused. For Outlook calendars, use the published
  ICS link.
- Passwords only go into temporary files with mode 600 in `/tmp`, removed at the end of the run.

## What it writes

Each account goes to `/icloud/persona/<label>/` (the label is the service name, `iCloud`, `Gmail`, `Outlook`, or the one chosen
in the dashboard):

| Folder | Format | How |
|---|---|---|
| `Posta/` | Maildir | **mbsync** (isync): `Sync Pull`, `Remove None`, `Expunge None`: nothing is ever deleted |
| `Calendario/<calendar>/` | one `.ics` per event | **vdirsyncer**, server read-only, the server wins |
| `Calendario/<calendar>/color` | the calendar's colour in Apple, e.g. `#FF2968FF` (0.2.16) | vdirsyncer `metasync`, next to `displayname` |
| `Contatti/` | one `.vcf` per contact | vdirsyncer, as above |

- **Gmail**: only the folder with the `\All` flag ("All Mail", found over IMAP because its name is localised) is copied. It
  holds every message once; labels are not copied.
- **Gmail contacts** (since 0.2.12): Google CardDAV, `https://www.googleapis.com/carddav/v1/principals/<email>/lists/`, with
  the same app-specific password. Gmail calendars still come only from the ICS link.
- Contacts need a CardDAV address: for Outlook and generic IMAP accounts, "Contacts" ends in an error instead of a silent
  success.
- **Calendars with an ICS link** (Gmail "secret address in iCal format", Outlook "publish calendar"): downloaded as they are.
- `exclude`: mail folders to skip (for example `Junk`).
- **Folders moved or deleted in iCloud** (since 0.2.13): only the folders the server lists now are synced. The old copy
  stays on the NAS as an archive; before, mbsync stopped every run with "far side box … cannot be opened anymore".
- **One error per service** (since 0.2.13): `pim-status.json` has `errors` (`mail`, `calendar`, `contacts`) for each account, so
  a mail error no longer stops calendars and contacts. `error` still holds all of them joined.
- A message deleted on the server stays in the Maildir with the `T` (trashed) flag: iCloud Control shows it as "no longer on
  the server".

## Frequency

- Mail every `PIM_MAIL_INTERVAL` seconds (900).
- Calendars every `PIM_DAV_INTERVAL` seconds (3600), contacts every `PIM_CONTACTS_INTERVAL` seconds (86400, since 0.2.10).
- "Sync now" in the dashboard creates `/config/pim-run-now` and starts everything right away.

During the run the account status in `pim-status.json` is "in progress" (since 0.2.4); at the end it holds the result.
