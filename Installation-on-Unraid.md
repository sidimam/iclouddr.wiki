# Installation on Unraid

One container per person, named `iclouddr-<user>`. The easiest way is to create it from iCloud Dashboard
(Administration → new user), which writes the template and the configuration. By hand:

## Template

| Field | Value |
|---|---|
| Repository | `ghcr.io/sidimam/iclouddr:0.2.9` (always an exact version, never `latest`) |
| Network | `bridge`, no published ports |
| Shell | `sh` |

### Folders

| In the container | On the NAS (example) | Notes |
|---|---|---|
| `/config` | `/mnt/user/appdata/iclouddr-<user>` | `config.yaml`, Apple session, logs, status |
| `/icloud/drive` | `/mnt/user/documents/<Person>/iCloud/iCloud Drive` | iCloud Drive |
| `/icloud/photos/personale/all` | `/mnt/user/media/photos/<Person>/iCloud/Personale` | personal library, year/month folders |
| `/icloud/photos/famiglia/all` | `/mnt/user/media/photos/<Person>/iCloud/Famiglia` | only for whoever downloads the shared library |
| `/icloud/pim` | `/mnt/user/documents/<Person>/iCloud` | notes and reminders |
| `/icloud/persona` | `/mnt/user/documents/<Person>` | linked accounts, one subfolder per account |

The `all/` segment in the photo paths is hard-coded in mandarons: mounting the folder there compensates for it.

### Variables

| Variable | Value | Why |
|---|---|---|
| `ENV_CONFIG_FILE_PATH` | `/config/config.yaml` | **required**: without it the app reads `/app/config.yaml`, which is empty |
| `PUID` / `PGID` | `99` / `100` | Unraid's `nobody:users` |
| `TZ` | `Europe/Rome` | times in the logs and in exported dates |
| `PIM_ENABLED` | `1` | `0` leaves only the original iclouddr |

The rest are in [[Configuration]].

## config.yaml

Generate it with `unraid/make_config.py`, identical for everyone except shared data:

```bash
python3 unraid/make_config.py iclouddr-<user> <Person> <apple-id> > /mnt/user/appdata/iclouddr-<user>/config.yaml
# whoever also downloads the "Home" folder of iCloud Drive and the shared photo library:
python3 unraid/make_config.py iclouddr-<user> <Person> <apple-id> --home --famiglia SharedSync-<id> > …/config.yaml
```

Unraid has no `python3`: run the script from a Mac, or inside a container that has it.

## First sign-in

1. Start the container: iclouddr asks for the password and the two-factor code.
2. From iCloud Dashboard: `#<user> auth` to the Telegram bot, then `#<user> 123456` with the code shown on the Apple devices
   (or "Send code" on the web page).
3. The session lasts about 90 days (`HSA-TRUST` cookie); the dashboard warns before it expires.

The PIM starts on its own two minutes after startup and uses the same session.

## Permissions

The PIM writes folders with mode `777` and files with `666` (since 0.1.1), as Unraid expects: SMB shares read them without
trouble.
