# Dati prodotti

## iCloud Drive e Foto (mandarons)

- `/icloud/drive/…`: la stessa struttura di iCloud Drive, escluse le cartelle in `ignore`.
- `/icloud/photos/personale/all/<anno>/<mese>/<nome originale>` e, per chi scarica la libreria condivisa,
  `/icloud/photos/famiglia/all/<anno>/<mese>/…`.
- Con `remove_obsolete: false` quello che viene cancellato da iCloud resta sul NAS.

## Note e promemoria (PIM)

In `/icloud/pim`:

| Percorso | Contenuto |
|---|---|
| `Note/<cartella>/<titolo>.html` | ogni nota come pagina HTML, con immagini e allegati in `_allegati/` accanto |
| `Note/indice.json` | elenco delle note, di quelle protette da password (non leggibili, solo elencate) e degli errori |
| `Promemoria/<lista>.json` | tutti i campi di ogni promemoria; avvisi, tag e ripetizioni solo per quelli ancora da fare (costano una richiesta l'uno) |
| `Promemoria/<lista>.md` | la stessa lista da leggere, con caselle e scadenze in formato italiano |

- Due note con lo stesso titolo nella stessa cartella non si sovrascrivono (0.2.1).
- La cartella `Note` viene sostituita intera solo a giro riuscito. Le copie temporanee `pim-note-…` lasciate a metà da un
  riavvio si cancellano al giro dopo (0.2.7).
- Le liste di promemoria cancellate su iCloud spariscono anche qui. Chi vuole lo storico tiene una copia che non cancella
  mai (a casa: il disco USB di backup).

## Elementi condivisi (0.2.6)

A ogni giro il PIM chiede ad Apple cosa la persona condivide con altri e lo scrive in `/config/pim-status.json`, chiave
`condivisi`:

- **note**: la nota o la sua cartella ha un record `Share`; nell'indice la voce ha `"shared": true`;
- **liste di promemoria**: la lista ha un record `Share`; nel JSON della lista c'è `"condivisa": true`;
- **iCloud Drive**: le voci con `shareID` / `share: FROM_ME`, e anche le cartelle condivise *con* la persona
  (`share: TO_ME`). Si scende solo nelle cartelle con `shareCount` > 0, quindi costa pochi secondi.

Le note e le liste che altri condividono con la persona stanno nel database condiviso di CloudKit e qui non compaiono.
iCloud Dashboard mostra gli elementi condivisi in blu.

## Elenco di cosa c'è su iCloud (0.2.9)

A fine giro `sitecustomize.py` scrive:

- `/config/elenco-icloud-drive.json.gz`
- `/config/elenco-icloud-foto.json.gz`

Formato: `{"kind": "drive" | "foto", "when": <epoch>, "files": ["/icloud/…", …]}`, con i percorsi del container.

- Con `remove_obsolete: false` guardando la cartella non si capisce più cosa è ancora su iCloud: l'elenco lo dice.
- Se una libreria di foto non si è potuta leggere, l'elenco delle foto **non** viene aggiornato, perché sarebbe incompleto.
- Le cartelle in `ignore` non compaiono.

iCloud Dashboard (≥ 3.21) lo usa per l'icona «su iCloud / non più su iCloud / solo sul NAS» accanto a ogni file e foto.

## Account collegati

Vedi [[Posta, calendari e contatti|Posta-calendari-contatti]].

## File di stato in /config

| File | Chi lo scrive | Contenuto |
|---|---|---|
| `icloud.log` | mandarons | log di Drive e Foto |
| `session_data/` | mandarons | sessione Apple |
| `pim-status.json` | PIM | esito, durata e conteggi dell'ultimo giro, errori, condivisi, stato degli account |
| `pim-accounts.json` | iCloud Dashboard | account collegati, con le password per app (permessi 600) |
| `pim-state/` | PIM | stato di mbsync e vdirsyncer |
| `elenco-icloud-*.json.gz` | sitecustomize | cosa c'è su iCloud |
