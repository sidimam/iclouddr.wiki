# Changelog

| Versione | Data | Novità |
|---|---|---|
| 0.2.9 | 9/11/2026 | A fine giro scrive l'elenco dei file e delle foto presenti su iCloud (`/config/elenco-icloud-{drive,foto}.json.gz`), usato da iCloud Dashboard per l'icona «su iCloud / solo sul NAS» |
| — | 8/11/2026 | `make_config.py` ignora `Documents/Claude`; `unraid/stackdump.py` per campionare il giro con `sys.remote_exec` |
| 0.2.8 | 6/11/2026 | Scadenza complessiva (`ICLOUDDR_HTTP_DEADLINE`, 300 s) per l'intestazione delle risposte: le risposte a goccia di Apple non bloccano più il giro di iCloud Drive |
| 0.2.7 | 6/11/2026 | Le esportazioni delle note lasciate a metà da un riavvio (`pim-note-…`) si cancellano al giro dopo |
| 0.2.6 | 5/11/2026 | Elenco degli elementi condivisi (note, liste di promemoria, iCloud Drive, anche le cartelle condivise con la persona) in `pim-status.json` |
| 0.2.5 | 5/11/2026 | Attesa massima predefinita su tutte le richieste HTTP di iclouddr; configurazione unica in `unraid/make_config.py` |
| 0.2.4 | 5/11/2026 | Stato «in corso» degli account durante il giro |
| 0.2.3 | 5/11/2026 | Cartella dell'account = nome del servizio (iCloud, Gmail, Outlook) o quella scelta dalla dashboard |
| 0.2.2 | 5/11/2026 | Percorsi tra virgolette nella configurazione di mbsync (etichette con spazi) |
| 0.2.1 | 5/11/2026 | Le note con lo stesso titolo nella stessa cartella non si sovrascrivono più |
| 0.2.0 | 5/11/2026 | Account collegati: posta, calendario e contatti (iCloud, Gmail, Outlook, IMAP) con mbsync e vdirsyncer, link ICS, «Sincronizza ora» |
| 0.1.1 | 5/11/2026 | Permessi di Unraid (777/666) sulle cartelle esportate; date dei promemoria in formato italiano |
| 0.1.0 | 5/11/2026 | Prima versione: mandarons/icloud-drive 2.3.0 + modulo PIM (note e promemoria via pyicloud, sola lettura) |
