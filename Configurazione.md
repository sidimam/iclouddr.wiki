# Configurazione

## config.yaml (mandarons/icloud-drive)

`unraid/make_config.py` genera la stessa configurazione per ogni persona. Le scelte principali:

| Chiave | Valore | Effetto |
|---|---|---|
| `drive.remove_obsolete` | `false` | i file cancellati da iCloud restano sul NAS |
| `drive.sync_interval` | `1800` | un giro di iCloud Drive ogni 30 minuti |
| `drive.ignore` | `Documents/Claude`, `Home` | cartelle saltate; `Home` (condivisa di famiglia) la scarica una sola persona (`--home`) |
| `photos.sync_interval` | `3600` | un giro delle foto ogni ora |
| `photos.remove_obsolete` | `false` | le foto cancellate da iCloud restano sul NAS |
| `photos.all_albums` | `false` | niente cartelle per album: solo le librerie |
| `photos.folder_format` | `%Y/%m` | cartelle anno/mese |
| `photos.filename_format` | `simple` | il nome originale del file |
| `photos.filters.libraries` | `PrimarySync` (+ `SharedSync-…` con `--famiglia`) | libreria personale, e quella condivisa per una sola persona |
| `photos.filters.file_sizes` | `original`, `live_video_original`, `original_alt` | originale, video dei Live Photo, RAW o alternativa |
| `app.max_threads` | `4` | scaricamenti in parallelo |
| `app.credentials.retry_login_interval` | `600` | nuovo tentativo di accesso ogni 10 minuti |

Gli album condivisi di iCloud (stream condivisi) non vengono scaricati: con `all_albums: false` iclouddr li salta.

## Variabili d'ambiente

### Modulo PIM

| Variabile | Default | Effetto |
|---|---|---|
| `PIM_ENABLED` | `1` | `0` spegne il modulo: resta l'iclouddr originale |
| `PIM_DEST` | `/icloud/pim` | dove scrivere note e promemoria |
| `PIM_PERSON` | `/icloud/persona` | cartella della persona per gli account collegati |
| `PIM_INTERVAL` | `21600` | secondi fra un giro di note e promemoria e l'altro (6 ore) |
| `PIM_MAIL_INTERVAL` | `900` | posta degli account collegati (15 minuti) |
| `PIM_DAV_INTERVAL` | `3600` | calendari e contatti (1 ora) |
| `PIM_START_DELAY` | `120` | attesa dopo l'avvio del container |
| `PIM_ONCE` | | `1` = un solo giro e poi esce (prove) |
| `PIM_STATUS` | `/config/pim-status.json` | stato dell'ultimo giro |
| `PIM_ACCOUNTS` | `/config/pim-accounts.json` | account collegati (lo scrive iCloud Dashboard) |
| `PIM_RUN_NOW` | `/config/pim-run-now` | se il file esiste, il giro parte subito |
| `PIM_SESSION_DIR` | `/config/session_data` | sessione Apple da copiare |

### Agganci di sitecustomize.py

| Variabile | Default | Effetto |
|---|---|---|
| `ICLOUDDR_HTTP_TIMEOUT` | `30,120` | connessione e lettura (secondi) per le richieste senza timeout; vuoto o `0` lo spegne |
| `ICLOUDDR_HTTP_DEADLINE` | `300` | tempo massimo per ricevere l'intestazione di una risposta (0.2.8) |
| `ICLOUDDR_ELENCO` | `1` | `0` non scrive l'elenco di cosa c'è su iCloud (0.2.9) |
| `ICLOUDDR_ELENCO_DIR` | `/config` | dove scrivere l'elenco |

### Dell'immagine originale

`ENV_CONFIG_FILE_PATH=/config/config.yaml` (obbligatoria), `PUID`, `PGID`, `TZ`.
