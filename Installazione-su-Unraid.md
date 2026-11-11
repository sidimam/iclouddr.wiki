# Installazione su Unraid

Un container per persona, chiamato `iclouddr-<utente>`. Il modo più semplice è crearlo da iCloud Dashboard
(Amministrazione → nuovo utente), che scrive il template e la configurazione. A mano:

## Template

| Campo | Valore |
|---|---|
| Repository | `ghcr.io/sidimam/iclouddr:0.2.9` (sempre una versione precisa, mai `latest`) |
| Rete | `bridge`, nessuna porta pubblicata |
| Shell | `sh` |

### Cartelle

| Nel container | Sul NAS (esempio) | Note |
|---|---|---|
| `/config` | `/mnt/user/appdata/iclouddr-<utente>` | `config.yaml`, sessione Apple, log, stato |
| `/icloud/drive` | `/mnt/user/documents/<Persona>/iCloud/iCloud Drive` | iCloud Drive |
| `/icloud/photos/personale/all` | `/mnt/user/media/photos/<Persona>/iCloud/Personale` | libreria personale, cartelle anno/mese |
| `/icloud/photos/famiglia/all` | `/mnt/user/media/photos/<Persona>/iCloud/Famiglia` | solo per chi scarica la libreria condivisa |
| `/icloud/pim` | `/mnt/user/documents/<Persona>/iCloud` | note e promemoria |
| `/icloud/persona` | `/mnt/user/documents/<Persona>` | account collegati, una sottocartella per account |

Il segmento `all/` nei percorsi delle foto è fisso nel codice di mandarons: si compensa montando la cartella lì.

### Variabili

| Variabile | Valore | Perché |
|---|---|---|
| `ENV_CONFIG_FILE_PATH` | `/config/config.yaml` | **obbligatoria**: senza, l'app legge `/app/config.yaml`, vuoto |
| `PUID` / `PGID` | `99` / `100` | utente `nobody:users` di Unraid |
| `TZ` | `Europe/Rome` | orari dei log e delle date esportate |
| `PIM_ENABLED` | `1` | `0` lascia solo l'iclouddr originale |

Le altre sono in [[Configurazione]].

## config.yaml

Si genera con `unraid/make_config.py`, uguale per tutti tranne i dati condivisi:

```bash
python3 unraid/make_config.py iclouddr-<utente> <Persona> <apple-id> > /mnt/user/appdata/iclouddr-<utente>/config.yaml
# chi scarica anche la cartella «Home» di iCloud Drive e la libreria foto condivisa:
python3 unraid/make_config.py iclouddr-<utente> <Persona> <apple-id> --home --famiglia SharedSync-<id> > …/config.yaml
```

Unraid non ha `python3`: lo script si lancia dal Mac, oppure dentro un container che lo ha.

## Primo accesso

1. Avvia il container: iclouddr chiede la password e il codice a due fattori.
2. Da iCloud Dashboard: `#<utente> auth` sul bot Telegram, poi `#<utente> 123456` con il codice arrivato sui dispositivi Apple
   (oppure «Invia codice» nella pagina web).
3. La sessione dura circa 90 giorni (cookie `HSA-TRUST`); la dashboard avvisa prima della scadenza.

Il PIM parte da solo due minuti dopo l'avvio e usa la stessa sessione.

## Permessi

Il PIM scrive cartelle con permessi `777` e file `666` (dalla 0.1.1), come si aspetta Unraid: le share SMB le leggono
senza problemi.
