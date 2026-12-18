# Configuration

## config.yaml (mandarons/icloud-drive)

`unraid/make_config.py` generates the same configuration for every person. The main choices:

| Key | Value | Effect |
|---|---|---|
| `drive.remove_obsolete` | `false` | files deleted from iCloud stay on the NAS |
| `drive.sync_interval` | `1800` | one iCloud Drive run every 30 minutes |
| `drive.ignore` | none (`--ignore`, repeatable) | skipped folders, for example a shared folder that another person already downloads |
| `photos.sync_interval` | `3600` | one photo run every hour |
| `photos.remove_obsolete` | `false` | photos deleted from iCloud stay on the NAS |
| `photos.all_albums` | `false` | no per-album folders: libraries only |
| `photos.folder_format` | `%Y/%m` | year/month folders |
| `photos.filename_format` | `simple` | the original file name |
| `photos.filters.libraries` | `PrimarySync` (+ `SharedSync-…` with `--shared-library`) | personal library, plus a shared one for one person only (`--famiglia ID` is kept as an alias for `--shared-library ID --shared-dest famiglia`) |
| `photos.filters.file_sizes` | `original`, `live_video_original`, `original_alt` | original, Live Photo video, RAW or alternative |
| `app.max_threads` | `4` | parallel downloads |
| `app.credentials.retry_login_interval` | `600` | retry sign-in every 10 minutes |

Shared iCloud albums (shared streams) are not downloaded: with `all_albums: false` iclouddr skips them.

## Environment variables

### First start (0.2.14)

| Variable | Default | Effect |
|---|---|---|
| `APPLE_ID` | | if `/config/config.yaml` is missing, generate it for this Apple ID |
| `PERSONA` | the Apple ID | name in the header of the generated file |
| `ICLOUD_IGNORE` | | comma-separated iCloud Drive folders to skip |

### PIM module

| Variable | Default | Effect |
|---|---|---|
| `PIM_ENABLED` | `1` | `0` turns the module off: only the original iclouddr runs |
| `PIM_DEST` | `/icloud/pim` | where notes and reminders are written |
| `PIM_PERSON` | `/icloud/persona` | the person's folder for linked accounts |
| `PIM_INTERVAL` | `86400` | seconds between notes and reminders runs (24 hours since 0.2.10; 6 hours before) |
| `PIM_MAIL_INTERVAL` | `900` | mail of linked accounts (15 minutes) |
| `PIM_POSTA_COMPLETA_S` | `21600` | mbsync on every mail folder at least this often; in between only the folders the server reports as changed (6 hours, since 0.4.10) |
| `PIM_DAV_INTERVAL` | `3600` | calendars (1 hour) |
| `PIM_CONTACTS_INTERVAL` | `86400` | contacts (24 hours; separate from calendars since 0.2.10) |
| `PIM_SPACE_INTERVAL` | `21600` | cloud storage usage of Google, OneDrive and IMAP accounts (6 hours, since 0.4.6) |
| `ICLOUDDR_ACCESSO_MAX_S` | `21600` | longest wait between sign-in attempts while Apple refuses the service (6 hours, since 0.4.7) |
| `PIM_START_DELAY` | `120` | wait after the container starts |
| `PIM_ONCE` | | `1` = a single run, then exit (testing) |
| `PIM_STATUS` | `/config/pim-status.json` | status of the last run |
| `PIM_ACCOUNTS` | `/config/pim-accounts.json` | linked accounts (written by iCloud Control) |
| `PIM_RUN_NOW` | `/config/pim-run-now` | if the file exists, the run starts right away |
| `PIM_SESSION_DIR` | `/config/session_data` | Apple session to copy |

### sitecustomize.py hooks

| Variable | Default | Effect |
|---|---|---|
| `ICLOUDDR_HTTP_TIMEOUT` | `30,120` | connect and read timeout (seconds) for requests without one; empty or `0` turns it off |
| `ICLOUDDR_HTTP_DEADLINE` | `300` | maximum time to receive a response's headers (0.2.8) |
| `ICLOUDDR_ELENCO` | `1` | `0` does not write the list of what is in iCloud (0.2.9) |
| `ICLOUDDR_ELENCO_DIR` | `/config` | where to write the list |
| `ICLOUDDR_PAUSA` | `/config/pausa.json` | file with the drives paused by iCloud Control (0.4.8); read by the iCloud Drive hook and by the PIM module |

### From the original image

`ENV_CONFIG_FILE_PATH=/config/config.yaml` (required), `PUID`, `PGID`, `TZ`.
