# Changelog

| Version | Date | Changes |
|---|---|---|
| 0.2.17 | 2026-12-04 | Reminder lists get their Apple colour: each `Promemoria/<list>.json` now has `colore` (`#rrggbb`) and `colore_sistema` (Apple system colour name, `null` for a custom colour), read from the `Color` field of the list's CloudKit record. Lists without a colour have `null` in both. Used by the family organiser to show each list in its colour, like the Reminders app |
| 0.2.16 | 2026-12-02 | Calendars also get their Apple colour: vdirsyncer syncs the `color` metadata (CalDAV `calendar-color`) and writes a `color` file next to `displayname` in each `Calendario/<calendar>/` folder (e.g. `#FF2968FF`). Used by the family organiser to colour its calendar like the Calendar app. Contacts are unchanged (CardDAV has no colour) |
| 0.2.15 | 2026-12-02 | The container stops in under a second: `pim-entrypoint.sh` stays PID 1, runs the original entrypoint as a child and forwards SIGTERM/SIGINT to the whole process group. Before, the original `/app/init.sh` shell was PID 1 and ignored SIGTERM, so every `docker stop` waited 10 s and then killed everything (exit 137); on 2026-12-02 Appdata Backup could not stop one container at all and left it stopped. If the app exits by itself the container still exits with its code |
| 0.2.14 | 2026-11-30 | Ready for anyone to install: `make_config.py` has no household folders built in (`--ignore`, `--shared-library`, `--shared-dest`; `--famiglia` kept as an alias). First start without `config.yaml`: with `APPLE_ID` the file is generated, otherwise the log explains what is missing and the container waits instead of restarting. New `accesso-apple` command for the first Apple sign-in from the terminal. Blank Unraid template `unraid/my-iclouddr.xml` |
| 0.2.13 | 2026-11-27 | Mail copies only the folders the server has now (IMAP LIST on every run, modified UTF-7 names decoded, one `Patterns` line per folder because mbsync limits line length). A folder moved or deleted in iCloud stays on the NAS as an archive instead of stopping every run with "far side box … cannot be opened anymore" (`Remove None`). Each service of an account has its own error (`errors` in `pim-status.json`): a mail error no longer stops calendars and contacts |
| 0.2.12 | 2026-11-23 | Gmail contacts: Google CardDAV (`https://www.googleapis.com/carddav/v1/principals/{email}/lists/`) with the same app-specific password as IMAP. Before, a Gmail account with contacts only stayed "pending" forever: there was no CardDAV preset and the empty result was recorded as a successful run. An account without a CardDAV address now reports an error |
| 0.2.11 | 2026-11-12 | At startup `/icloud` is given to `PUID:PGID` (not recursively) before the original entrypoint: otherwise its `chown -R abc:abc /icloud` ran on every freshly created container and went through all the mounts, changing the ctime of every photo and document, so Immich's watcher queued them all again (130,000 failing `LibrarySyncFiles` jobs on 12/11/2026) |
| 0.2.10 | 2026-11-12 | Notes, reminders and contacts once a day (`PIM_INTERVAL` and the new `PIM_CONTACTS_INTERVAL` default to 86400); calendars stay hourly (`PIM_DAV_INTERVAL`) |
| 0.2.9 | 2026-11-09 | At the end of a run, writes the list of files and photos present in iCloud (`/config/elenco-icloud-{drive,foto}.json.gz`), used by iCloud Control for the "in iCloud / NAS only" icon |
| — | 2026-11-08 | `make_config.py` ignores `Documents/Claude`; `unraid/stackdump.py` samples a run with `sys.remote_exec` |
| 0.2.8 | 2026-11-06 | Overall deadline (`ICLOUDDR_HTTP_DEADLINE`, 300 s) for response headers: trickling responses from Apple no longer stall the iCloud Drive run |
| 0.2.7 | 2026-11-06 | Note exports left half-done by a restart (`pim-note-…`) are removed on the next run |
| 0.2.6 | 2026-11-05 | List of shared items (notes, reminder lists, iCloud Drive, including folders shared with the person) in `pim-status.json` |
| 0.2.5 | 2026-11-05 | Default time limit on every iclouddr HTTP request; single configuration in `unraid/make_config.py` |
| 0.2.4 | 2026-11-05 | "In progress" account status during a run |
| 0.2.3 | 2026-11-05 | Account folder = service name (iCloud, Gmail, Outlook) or the one chosen in the dashboard |
| 0.2.2 | 2026-11-05 | Quoted paths in the mbsync configuration (labels with spaces) |
| 0.2.1 | 2026-11-05 | Notes with the same title in the same folder no longer overwrite each other |
| 0.2.0 | 2026-11-05 | Linked accounts: mail, calendar and contacts (iCloud, Gmail, Outlook, IMAP) with mbsync and vdirsyncer, ICS links, "Sync now" |
| 0.1.1 | 2026-11-05 | Unraid permissions (777/666) on exported folders; reminder dates in Italian format |
| 0.1.0 | 2026-11-05 | First version: mandarons/icloud-drive 2.3.0 + PIM module (notes and reminders via pyicloud, read-only) |
