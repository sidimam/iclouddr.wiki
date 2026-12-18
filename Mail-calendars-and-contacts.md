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
- Since 2024 Outlook.com requires OAuth: with a password alone sign-in is refused. Since 0.4.0 Outlook and Gmail accounts can
  be linked with read-only OAuth instead (see below); without it, Outlook calendars can still come from a published ICS link.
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
  the same app-specific password. Gmail calendars still come only from the ICS link. With OAuth (since 0.4.2) contacts and calendars come from the read-only People and Calendar APIs instead: Google serves CalDAV/CardDAV only with write scopes.
- Contacts need a CardDAV address: for Outlook and generic IMAP accounts, "Contacts" ends in an error instead of a silent
  success.
- **Calendars with an ICS link** (Gmail "secret address in iCal format", Outlook "publish calendar"): downloaded as they are.
- `exclude`: mail folders to skip (for example `Junk`).
- **Folders moved or deleted in iCloud** (since 0.2.13): only the folders the server lists now are synced. The old copy
  stays on the NAS as an archive; before, mbsync stopped every run with "far side box … cannot be opened anymore".
- **One error per service** (since 0.2.13): `pim-status.json` has `errors` (`mail`, `calendar`, `contacts`) for each account, so
  a mail error no longer stops calendars and contacts. `error` still holds all of them joined.
- **Only what changed** (since 0.4.10): before mbsync, one IMAP session reads every folder with its counts (`LIST-STATUS`,
  RFC 5819, one command instead of one `STATUS` per folder) and `HIGHESTMODSEQ` (CONDSTORE, RFC 7162), which changes even
  when a message is only read or moved. Compared with the last successful run (`/config/pim-state/<account>/posta-stato.json`):
  - nothing changed: mbsync does not run;
  - some folders changed: mbsync runs on those only;
  - first run, missing counts, no `HIGHESTMODSEQ`: mbsync runs on every folder, and in any case every
    `PIM_POSTA_COMPLETA_S` (6 hours).

  `pim-status.json` shows `"mbsync": "nessuna" | "<n>" | "tutte"` for each run. Servers without these extensions work as
  before. With 112 folders and 68,000 messages a run with no new mail went from 75–99 s to about 1.5 s.
- A message deleted on the server stays in the Maildir with the `T` (trashed) flag: iCloud Control shows it as "no longer on
  the server".

## Outlook and Gmail with OAuth (0.4.0)

An Outlook or Gmail account can be linked with **read-only OAuth** from iCloud Control (3.46.0 or later, "Link with
Microsoft/Google"): the person gives consent in their own browser, and the dashboard writes `"auth": "oauth"` and
`"oauth": {provider, client_id, client_secret, refresh_token, connected_at}` into the account (mode 600). The apps are
registered once by the administrator: see `docs/oauth-registrazione.md` in the icloud-control repository.

| Service | Outlook (Microsoft Graph) | Gmail (Google APIs) |
|---|---|---|
| Mail | `Posta/<folder>/` (INBOX = Inbox), Maildir, Graph delta queries | `Posta/[Gmail]/Tutti i messaggi/`: the same folder as the IMAP copy, messages already there are not downloaded again (Message-ID) |
| Files | `One Drive/<path>` | `Google Drive/<path>`; Docs/Sheets/Slides exported to .docx/.xlsx/.pptx, Drawings to .pdf |
| Notes | `One Drive/OneNote/<notebook>/<group>/<section>/<page>.html`, images and attachments in `<page>_file/` | — |
| Calendars | `Calendario/<calendar>/*.ics` converted from Graph (recurrences as RRULE; single modified occurrences are not) | read-only Google Calendar API converted to `.ics` (since 0.4.2; a series and its exceptions in one file, cancelled occurrences as EXDATE) |
| Contacts | `Contatti/<address book>/*.vcf` (vCard 3.0) | read-only People API, `Contatti/default/` (since 0.4.2; same file names as with CardDAV) |

- Scopes: Graph `Mail.Read Files.Read Notes.Read Calendars.Read Contacts.Read offline_access User.Read`; Google
  `gmail.readonly drive.readonly calendar.readonly contacts.readonly openid email`. No write scope.
- The access token is renewed every hour. Microsoft rotates the refresh token on each renewal: the new one goes to
  `/config/pim-state/<account>/oauth.json` (600). Revoked or expired access → a "link again" error in `pim-status.json`
  (`accounts.<id>.oauth.ricollega`), shown and notified by iCloud Control.
- The token is only sent to Microsoft or Google hosts over https; downloads that Graph redirects elsewhere (One Drive) go
  without it. File and folder names from the cloud are cleaned (no `..`, `/` or control characters) and checked to stay
  inside the destination folder.
- Mail and files are never deleted from the NAS (a file moved on One Drive or Drive is moved here too); calendars and contacts
  follow the server, and whatever disappears goes to `.cancellati-da-icloud/` as for iCloud. A calendar that cannot be read
  (holidays, birthdays) does not stop the others and loses nothing.
- Only the Python standard library: no new package in the image.

## Frequency

- Mail every `PIM_MAIL_INTERVAL` seconds (900).
- Calendars every `PIM_DAV_INTERVAL` seconds (3600), contacts every `PIM_CONTACTS_INTERVAL` seconds (86400, since 0.2.10).
- One Drive, OneNote and Google Drive (OAuth accounts only) every `PIM_DRIVE_INTERVAL` seconds (3600, since 0.4.0).
- Google Docs, Sheets and Slides above Google's 10 MB export limit stay on Google Drive only (since 0.4.3): the run still succeeds and they are listed in `accounts.<id>.drive.avvisi` of `pim-status.json` (name, path, dates, size when Google gives one, link), shown by iCloud Control as a yellow alert.
- "Sync now" in the dashboard creates `/config/pim-run-now` and starts everything right away.

During the run the account status in `pim-status.json` is "in progress" (since 0.2.4); at the end it holds the result.
