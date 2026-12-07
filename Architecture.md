# Architecture

```
container iclouddr-<person>
├── /usr/local/bin/pim-entrypoint.sh      starts the PIM in the background, then execs the original startup
│   ├── PIM module  (/opt/pim/venv, pyicloud 2026.11.2, vdirsyncer 0.21.0, mbsync)
│   │     notes, reminders, shared items, linked accounts
│   └── original docker-entrypoint.sh  →  mandarons/icloud-drive (Drive and Photos)
│         + sitecustomize.py: HTTP time limits, list of what is in iCloud
└── /config   config.yaml, session_data (Apple session), logs, PIM status, lists
```

## Image

The `Dockerfile` starts from `mandarons/icloud-drive:2.4.0` **pinned by digest** (plus `apk upgrade` on every build since 0.3.2) (`ARG BASE=…@sha256:…`): an upstream release
never gets in on its own (see [[Updates]]). On top it adds:

- `isync` (mbsync) from the Alpine packages, for mail;
- a **separate Python environment** in `/opt/pim/venv` with `pyicloud==2026.11.2` and `vdirsyncer==0.21.0`. The PIM's
  libraries and iclouddr's never touch: upgrading one cannot break the other;
- the PIM code in `/opt/pim/`;
- `sitecustomize.py` in the `site-packages` of iclouddr's Python (3.14);
- `pim-entrypoint.sh` as the new `ENTRYPOINT`, with the original `CMD` unchanged.

## Startup

`pim-entrypoint.sh`:

1. unless `PIM_ENABLED` is `0`, starts a background loop that runs `pim.py` as user `abc` (the same user as the original
   image) and restarts it 60 seconds after it exits;
2. hands over with `exec` to the original startup (`/usr/local/bin/docker-entrypoint.sh`), which sets UID/GID and starts
   mandarons/icloud-drive as usual.

The PIM waits `PIM_START_DELAY` seconds (120) before its first run, so iclouddr starts first.

## Apple session

There is one session only, iclouddr's, in `/config/session_data`, renewed with 2FA from iCloud Control. On every run the
PIM makes a **copy in `/tmp`**, adds the `….cookiejar` file pyicloud expects and works on that copy: it never rewrites
iclouddr's session files and never asks for a second code. When the session expires it is renewed once and works for both.

## sitecustomize.py

Python loads `sitecustomize` at startup, before iclouddr's code. The file adds:

- **HTTP time limits (0.2.5)**: every `requests` call without a timeout gets `ICLOUDDR_HTTP_TIMEOUT`
  (connect 30 s, read 120 s). Requests that already set a timeout, such as downloads, are unchanged;
- **overall deadline (0.2.8)**: if the response headers do not arrive within `ICLOUDDR_HTTP_DEADLINE` seconds (300), the
  connection is closed. This is for when Apple trickles data (about 1 KB/s): the read timeout applies to each single read and
  never fires, so the iCloud Drive run used to hang for hours. When the deadline passes the request fails and iclouddr retries;
- **list of what is in iCloud (0.2.9)**: a `MetaPathFinder` wraps `src.sync_drive.sync_drive` and
  `src.sync_photos.sync_photos` / `_sync_albums_by_configuration` when they are imported. At the end of a run those functions
  already know which local files match items present in iCloud; the hook writes them to
  `/config/elenco-icloud-{drive,foto}.json.gz` (see [[Output files|Output-files]]);
- **file names that stay in the folder (0.4.4)**: iCloud returns names URL-encoded and iclouddr decodes them with `unquote`
  before building the local path, so a name like `..%2F..%2Fx` became `../../x` and could land outside the person's folder.
  The hook replaces `unquote` in the modules that build paths (`src.drive_folder_processing`, `src.drive_parallel_download`,
  `src.sync_drive`, `src.migration_check`, `src.photo_path_utils`) with `nome_sicuro`: a decoded `/` becomes `∕` (U+2215,
  which looks the same), null bytes are dropped and a name that is just `.` or `..` becomes `_.`/`_..`. Ordinary names do not
  change, so nothing is downloaded again. Both finders carry an `_iclouddr` marker and skip each other, so a second load of
  `sitecustomize` cannot recurse.

Every hook sits inside a `try`: an error there never prevents iclouddr from starting.

## PIM module

`pim.py` does three jobs, each on its own interval:

| Job | Interval | File |
|---|---|---|
| Notes, reminders, shared items | `PIM_INTERVAL` (24 h) | `pim.py`, `condivisi.py` |
| Mail of linked accounts | `PIM_MAIL_INTERVAL` (15 min) | `accounts_sync.py` |
| Calendars of linked accounts | `PIM_DAV_INTERVAL` (1 h) | `accounts_sync.py` |
| Contacts of linked accounts | `PIM_CONTACTS_INTERVAL` (24 h) | `accounts_sync.py` |

The file `/config/pim-run-now` (created by the "Sync now" button in iCloud Control) starts everything right away.
The status of every run goes to `/config/pim-status.json`.
