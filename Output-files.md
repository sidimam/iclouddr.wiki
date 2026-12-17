# Output files

## iCloud Drive and Photos (mandarons)

- `/icloud/drive/…`: the same structure as iCloud Drive, minus the folders in `ignore`.
- `/icloud/photos/personale/all/<year>/<month>/<original name>` and, for whoever downloads the shared library,
  `/icloud/photos/famiglia/all/<year>/<month>/…`.
- With `remove_obsolete: false`, whatever is deleted from iCloud stays on the NAS.

## Notes and reminders (PIM)

In `/icloud/pim` (folder and file names are in Italian):

| Path | Contents |
|---|---|
| `Note/<folder>/<title>.html` | each note as an HTML page, with images and attachments in `_allegati/` next to it |
| `Note/indice.json` | list of notes, of password-protected ones (unreadable, listed only) and of errors |
| `Promemoria/<list>.json` | every field of every reminder; alarms, tags and recurrence only for open ones (each costs one request). Top-level keys: `lista`, `id`, `condivisa`, `colore`, `colore_sistema` |
| `Promemoria/<list>.md` | the same list to read, with checkboxes and due dates in Italian format |

- Two notes with the same title in the same folder no longer overwrite each other (0.2.1).
- Each reminder list carries its Apple colour (0.2.17), read from the `Color` field of the list's CloudKit record:
  `colore` is the hex value `#rrggbb` (from `daHexString`, or from the red/green/blue channels if that is missing) and
  `colore_sistema` the Apple system colour name (`yellow`, `green`, `blue`…), or `null` for a custom colour. Lists that never
  had a colour chosen have `null` in both (blue in the app).
- The `Note` folder is replaced as a whole only after a successful run. Temporary `pim-note-…` copies left half-done by a
  restart are removed on the next run (0.2.7).
- Reminder lists deleted in iCloud disappear here too. Keep a never-deleting copy if you want history (at home: the USB
  backup disk).

## Shared items (0.2.6)

On every run the PIM asks Apple what the person shares with others and writes it to `/config/pim-status.json`, key
`condivisi`:

- **notes**: the note or its folder has a `Share` record; in the index the entry has `"shared": true`;
- **reminder lists**: the list has a `Share` record; the list's JSON has `"condivisa": true`;
- **iCloud Drive**: items with `shareID` / `share: FROM_ME`, and also folders shared *with* the person (`share: TO_ME`).
  It only descends into folders with `shareCount` > 0, so it takes a few seconds.

Notes and lists that others share with the person live in CloudKit's shared database and do not appear here.
iCloud Control shows shared items in blue.

## List of what is in iCloud (0.2.9)

At the end of a run `sitecustomize.py` writes:

- `/config/elenco-icloud-drive.json.gz`
- `/config/elenco-icloud-foto.json.gz`

Format: `{"kind": "drive" | "foto", "when": <epoch>, "files": ["/icloud/…", …]}`, with container paths.

- With `remove_obsolete: false` you can no longer tell from the folder what is still in iCloud: the list does.
- If a photo library could not be read, the photo list is **not** updated, because it would be incomplete.
- Folders in `ignore` are not listed.

iCloud Control (≥ 3.21) uses it for the "in iCloud / no longer in iCloud / NAS only" icon next to every file and photo.

Since 0.3.0 the list has `"version": 2` and says whether it can be trusted: `complete` is `false` when a file, an album or a
folder raised an error during the run (mandarons skips them with `except Exception: pass`, so they would be missing from the
list without anyone knowing); `errors` (first 50) and `n_errors` say which. The Drive list also has `ignore` (excluded
folders) and `meta` (`{path: [size, iCloud modification time]}`). iCloud Control never treats a missing item as deleted
unless the list is complete.

Since 0.3.1 every error carries its path: `incomplete_paths` lists the folders and files the run could not read, and only
what is below them stays "to be checked"; the rest of the list is valid (`complete: true`). Real case: in the `Passwords`
folder shared by Simone, Apple answers 400 to the others when they list `Passwords/<person>`, on every run. An error with
no path (the root, a photo album) or more than 500 paths still makes the whole list incomplete.

## Deleted in iCloud: set aside, never deleted (0.3.0)

Notes, reminders, calendars and contacts are an exact copy of the cloud. Before 0.3.0 something deleted in iCloud (or
Gmail, Outlook) disappeared from the NAS on the next run, with no bin. Since 0.3.0 `pim/cancellati.py` moves it first to

    <base>/.cancellati-da-icloud/<scope>/<YYYY-MM-DD_HHMMSS>/<original path>

with a `manifest.json` (original path, id, title, list or collection, time). Nothing is deleted there: iCloud Control shows
it in its Compare page and, only when asked, moves it to its bin with the chosen retention.

| Scope | Base | How a deletion is detected |
|---|---|---|
| `note` | person's PIM folder | note of the previous export (`Note/indice.json`) no longer in iCloud; attachments copied |
| `promemoria` | person's PIM folder | reminder no longer in any list (a moved reminder does not count); empty list gone, unless renamed (same id) |
| `calendario`, `contatti` | account folder | hard-link snapshot before vdirsyncer; after a successful run, files that are gone were deleted on the server |

Safety: if iCloud returns no notes or no lists at all while the NAS has some, the export stops (`ElencoSospetto`) and the
copy is left as it is; if vdirsyncer fails nothing is concluded; the snapshot is always removed. `pim-status.json` has
`da_parte` with the count per scope.

**Mail.** At the end of each run `sync_mail` counts the messages of each server folder (IMAP `STATUS`, nothing downloaded)
and writes `/config/inventario/posta-<account>.json` (`completo`, `cartelle` with `messaggi` and `uidvalidity`). iCloud
Control compares it with the Maildir copy: a message deleted on the server already has the `T` flag (mbsync with
`Expunge None`); a folder the server no longer has must be confirmed by two complete counts in a row.

## Linked accounts

See [[Mail, calendars and contacts|Mail-calendars-and-contacts]].

## Status files in /config

| File | Written by | Contents |
|---|---|---|
| `icloud.log` | mandarons | Drive and Photos log |
| `session_data/` | mandarons | Apple session |
| `pim-status.json` | PIM | result, duration and counts of the last run, errors, shared items, account status, items set aside (`da_parte`, 0.3.0), cloud storage (`spazio` and `accounts.<id>.spazio`, 0.4.6), hash of the session used (`sessione`) and whether it had expired (`sessione_scaduta`, 0.4.6) |
| `inventario/posta-<account>.json` | PIM (0.3.0) | message count of each server folder, for the mail comparison in iCloud Control |
| `pim-accounts.json` | iCloud Control | linked accounts, with app-specific passwords (mode 600) |
| `pim-state/` | PIM | mbsync and vdirsyncer state |
| `elenco-icloud-*.json.gz` | sitecustomize | what is in iCloud |
| `accesso-apple.json` | sitecustomize (0.4.7) | only while Apple refuses the service at sign-in: since when (`dal`), last attempt (`ultimo`), attempts, next attempt (`prossimo`), HTTP code, error; removed when Apple answers again |
| `pausa.json` | written by iCloud Control 3.63 (read by iclouddr 0.4.8) | drives on pause: `icloud` (since when, epoch seconds; 0 = running) and `accounts` (`{"<account id>": since}`) for Google Drive and OneDrive; delete it or set the values to 0 to resume |
