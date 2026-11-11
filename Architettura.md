# Architettura

```
container iclouddr-<persona>
├── /usr/local/bin/pim-entrypoint.sh      avvia il PIM in background, poi exec dell'avvio originale
│   ├── modulo PIM  (/opt/pim/venv, pyicloud 2026.10.1, vdirsyncer 0.19.3, mbsync)
│   │     note, promemoria, condivisi, account collegati
│   └── docker-entrypoint.sh originale  →  mandarons/icloud-drive (Drive e Foto)
│         + sitecustomize.py: attese massime HTTP, elenco di cosa c'è su iCloud
└── /config   config.yaml, session_data (sessione Apple), log, stato del PIM, elenchi
```

## Immagine

Il `Dockerfile` parte da `mandarons/icloud-drive:2.3.0` **fissata per digest** (`ARG BASE=…@sha256:…`): un aggiornamento a
monte non entra mai da solo (vedi [[Aggiornamenti]]). Sopra aggiunge:

- `isync` (mbsync) dai pacchetti Alpine, per la posta;
- un **ambiente Python separato** in `/opt/pim/venv` con `pyicloud==2026.10.1` e `vdirsyncer==0.19.3`. Le librerie del PIM
  e quelle di iclouddr non si toccano: aggiornare l'una non rompe l'altra;
- il codice del PIM in `/opt/pim/`;
- `sitecustomize.py` nelle `site-packages` del Python di iclouddr (3.14);
- `pim-entrypoint.sh` come nuovo `ENTRYPOINT`, con il `CMD` originale invariato.

## Avvio

`pim-entrypoint.sh`:

1. se `PIM_ENABLED` non è `0`, avvia in background un ciclo che lancia `pim.py` come utente `abc` (lo stesso dell'immagine
   originale) e, se termina, lo riavvia dopo 60 secondi;
2. passa il controllo con `exec` all'avvio originale (`/usr/local/bin/docker-entrypoint.sh`), che sistema UID/GID e avvia
   mandarons/icloud-drive come sempre.

Il PIM aspetta `PIM_START_DELAY` secondi (120) prima del primo giro, per lasciare partire prima iclouddr.

## Sessione Apple

C'è una sola sessione, quella di iclouddr in `/config/session_data`, rinnovata con il 2FA da iCloud Dashboard. A ogni giro il
PIM ne fa una **copia in `/tmp`**, aggiunge il file `….cookiejar` che si aspetta pyicloud e lavora su quella copia: non riscrive
mai i file di sessione di iclouddr e non chiede un secondo codice. Quando la sessione scade, si rinnova una volta sola e vale
per tutti e due.

## sitecustomize.py

Python carica `sitecustomize` all'avvio, prima del codice di iclouddr. Il file:

- **attese massime HTTP (0.2.5)**: a ogni richiesta di `requests` senza timeout assegna `ICLOUDDR_HTTP_TIMEOUT`
  (connessione 30 s, lettura 120 s). Le richieste che hanno già un timeout, come gli scaricamenti, non cambiano;
- **scadenza complessiva (0.2.8)**: se l'intestazione della risposta non arriva entro `ICLOUDDR_HTTP_DEADLINE` secondi (300),
  chiude la connessione. Serve quando Apple manda i dati a goccia (circa 1 KB/s): il timeout di lettura vale per ogni singola
  lettura e in quel caso non scatta mai. Il giro di iCloud Drive restava così appeso per ore. Allo scadere la richiesta
  fallisce e iclouddr riprova;
- **elenco di cosa c'è su iCloud (0.2.9)**: un `MetaPathFinder` avvolge `src.sync_drive.sync_drive` e
  `src.sync_photos.sync_photos` / `_sync_albums_by_configuration` quando vengono importati. A fine giro quelle funzioni sanno
  già quali file locali corrispondono a elementi presenti su iCloud; l'aggancio li scrive in
  `/config/elenco-icloud-{drive,foto}.json.gz` (vedi [[Dati prodotti|Dati-prodotti]]).

Ogni aggancio è dentro un `try`: un errore lì non impedisce mai l'avvio di iclouddr.

## Modulo PIM

`pim.py` fa tre cose, ognuna con il suo intervallo:

| Lavoro | Intervallo | File |
|---|---|---|
| Note, promemoria, elementi condivisi | `PIM_INTERVAL` (6 h) | `pim.py`, `condivisi.py` |
| Posta degli account collegati | `PIM_MAIL_INTERVAL` (15 min) | `accounts_sync.py` |
| Calendari e contatti degli account collegati | `PIM_DAV_INTERVAL` (1 h) | `accounts_sync.py` |

Il file `/config/pim-run-now` (lo crea il pulsante «Sincronizza ora» di iCloud Dashboard) fa ripartire subito tutto.
Lo stato di ogni giro va in `/config/pim-status.json`.
