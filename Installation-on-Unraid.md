# Installation on Unraid

One container per person, named `iclouddr-<user>`. The easiest way is to install
[iCloud Control](https://github.com/sidimam/icloud-control) and follow its first-run setup: it asks for the destination
folders, creates the container with those paths, writes the template and `config.yaml` and does the first Apple sign-in
from the browser. To install iclouddr on its own, use the published template `unraid/my-iclouddr.xml` (since 0.2.14):
rename the container, fill in `APPLE_ID` and the folders, start it, then do the first sign-in (below). By hand:

## Template

| Field | Value |
|---|---|
| Repository | `ghcr.io/sidimam/iclouddr:0.2.14` (always an exact version, never `latest`) |
| Network | `bridge`, no published ports |
| Shell | `sh` |

### Folders

| In the container | On the NAS (example) | Notes |
|---|---|---|
| `/config` | `/mnt/user/appdata/iclouddr-<user>` | `config.yaml`, Apple session, logs, status |
| `/icloud/drive` | `/mnt/user/documents/<Person>/iCloud/iCloud Drive` | iCloud Drive |
| `/icloud/photos/personale/all` | `/mnt/user/photos/<Person>/iCloud/Personale` | personal library, year/month folders; leave it out to skip photos |
| `/icloud/photos/<shared-dest>/all` | `/mnt/user/photos/<Person>/iCloud/<Shared>` | only for whoever downloads a shared library |
| `/icloud/pim` | `/mnt/user/documents/<Person>/iCloud` | notes and reminders |
| `/icloud/persona` | `/mnt/user/documents/<Person>` | linked accounts, one subfolder per account |

The `all/` segment in the photo paths is hard-coded in mandarons: mounting the folder there compensates for it.

### Variables

| Variable | Value | Why |
|---|---|---|
| `ENV_CONFIG_FILE_PATH` | `/config/config.yaml` | **required**: without it the app reads `/app/config.yaml`, which is empty |
| `PUID` / `PGID` | `99` / `100` | Unraid's `nobody:users` |
| `TZ` | your time zone (Unraid adds it) | times in the logs and in exported dates |
| `PIM_ENABLED` | `1` | `0` leaves only the original iclouddr |
| `APPLE_ID` | the Apple ID e-mail | since 0.2.14: if `/config/config.yaml` is missing, it is generated at startup |
| `PERSONA` | the person's name | header of the generated `config.yaml` |
| `ICLOUD_IGNORE` | comma-separated folders | iCloud Drive folders to skip in the generated `config.yaml` |

The rest are in [[Configuration]].

## config.yaml

Since 0.2.14 there are three ways, all producing the same file (`unraid/make_config.py`, identical for everyone except
shared data):

- iCloud Control writes it when it creates the person;
- the container writes it at first start from `APPLE_ID` (and `PERSONA`, `ICLOUD_IGNORE`); without the photo mount the
  `photos` section is left out;
- by hand, also from inside the container (Unraid has no `python3`):

```bash
docker exec iclouddr-<user> sh -c 'python3 /opt/iclouddr/make_config.py iclouddr-<user> <Person> <apple-id> > /config/config.yaml'
# skip folders, and download a shared photo library (only one person needs to):
python3 /opt/iclouddr/make_config.py iclouddr-<user> <Person> <apple-id> --ignore "Shared folder" --shared-library SharedSync-<id> --shared-dest Shared
```

Without `config.yaml` and without `APPLE_ID` the container explains in its log what is missing and waits (it checks every
30 seconds) instead of restarting in a loop.

## First sign-in

Either:

- **from the browser**: in iCloud Control, the "Apple sign-in" step of the setup or "First Apple sign-in" on the person's
  card. The password goes into the container's keyring through stdin (never on a command line, never in iCloud Control's
  files), then the 6-digit code is asked on the same page;
- **from the Unraid terminal** (since 0.2.14): `docker exec -it iclouddr-<user> accesso-apple`, then the password,
  `y` to "Save password in keyring?" and the code. With older images:
  `docker exec -it iclouddr-<user> su-exec abc icloud --username=<apple-id> --session-directory=/config/session_data`.

Later renewals: `#<user> auth` and `#<user> 123456` to the Telegram bot, or "Re-authenticate" on the web page. The session
lasts about 90 days (`HSA-TRUST` cookie); the dashboard warns before it expires.

The PIM starts on its own two minutes after startup and uses the same session.

## Permissions

The PIM writes folders with mode `777` and files with `666` (since 0.1.1), as Unraid expects: SMB shares read them without
trouble.
