# iclouddr

Immagine Docker per scaricare sul NAS di casa (Unraid) **tutto quello che una persona ha su iCloud**, in sola lettura:

| Cosa | Da dove | Chi lo fa |
|---|---|---|
| iCloud Drive | iCloud | [mandarons/icloud-drive](https://github.com/mandarons/icloud-docker), invariato |
| Foto (libreria personale e libreria condivisa) | iCloud | mandarons/icloud-drive, invariato |
| Note e promemoria | iCloud (CloudKit) | modulo **PIM** di questo repository |
| Posta, calendari e contatti | iCloud, Gmail, Outlook, altro IMAP | modulo PIM (account collegati) |

Niente viene mai scritto verso Apple o verso gli altri servizi: si scarica soltanto.

L'immagine è `ghcr.io/sidimam/iclouddr:<versione>` (solo `linux/amd64`). Si gestisce da
[iCloud Dashboard](https://github.com/sidimam/icloud-dashboard), che crea i container, rinnova la sessione Apple con il codice
a due fattori via Telegram, aggiunge gli account collegati e mostra cosa c'è sul NAS e cosa è ancora su iCloud.

## Pagine

- [[Architettura]]: come è fatta l'immagine e perché il programma originale resta intatto
- [[Installazione su Unraid|Installazione-su-Unraid]]: template, cartelle, primo accesso
- [[Configurazione]]: `config.yaml` unico, variabili d'ambiente
- [[Dati prodotti|Dati-prodotti]]: cosa finisce sul NAS e in quali file
- [[Posta, calendari e contatti|Posta-calendari-contatti]]: account collegati
- [[Aggiornamenti]]: nuove versioni di mandarons/icloud-drive e di questa immagine
- [[Risoluzione dei problemi|Risoluzione-dei-problemi]]
- [[Changelog]]

## In breve

- L'immagine parte da `mandarons/icloud-drive` **fissata per digest** e ne lascia intatti codice e avvio.
- Il modulo PIM è un processo separato con il suo ambiente Python: se si guasta, Drive e Foto continuano.
- La sessione Apple è una sola, quella di iclouddr: il PIM ne usa una copia e non chiede un secondo 2FA.
- `sitecustomize.py` aggiunge, senza toccare il codice originale, attese massime sulle richieste HTTP e (dalla 0.2.9)
  l'elenco di cosa è presente su iCloud.

Licenza BSD-3-Clause, come l'immagine di partenza (© 2021 Mandar Patil per mandarons/icloud-docker).
