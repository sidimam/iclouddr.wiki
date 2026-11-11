# Posta, calendari e contatti

Dalla 0.2.0 il PIM copia sul NAS anche posta, calendari e contatti di uno o più **account collegati** di ogni persona:
iCloud, Gmail, Outlook o un altro server IMAP. Sempre in sola lettura.

## Dove si configurano

In iCloud Dashboard (scheda dell'utente → Account collegati). La dashboard scrive `/config/pim-accounts.json` (permessi 600):

```json
{"accounts": [{"id": "icloud", "type": "icloud", "label": "iCloud", "email": "…", "password": "<password per app>",
               "mail": true, "calendar": true, "contacts": true, "ics": ["https://…"], "exclude": ["Junk"]}]}
```

- Per iCloud e Gmail serve una **password per app** (appleid.apple.com, myaccount.google.com), non la password dell'account.
- Outlook.com dal 2024 vuole OAuth: con la sola password l'accesso viene rifiutato. Per i calendari Outlook resta il link ICS
  pubblicato.
- Le password vanno solo in file temporanei con permessi 600 in `/tmp`, cancellati a fine giro.

## Cosa scrive

Ogni account in `/icloud/persona/<etichetta>/` (l'etichetta è il nome del servizio, `iCloud`, `Gmail`, `Outlook`, o quella
scelta nella dashboard):

| Cartella | Formato | Come |
|---|---|---|
| `Posta/` | Maildir | **mbsync** (isync): `Sync Pull`, `Remove None`, `Expunge None`: niente viene mai cancellato |
| `Calendario/<calendario>/` | un `.ics` per evento | **vdirsyncer**, server in sola lettura, il server vince |
| `Contatti/` | un `.vcf` per contatto | vdirsyncer, come sopra |

- **Gmail**: si copia solo la cartella con il flag `\All` («Tutti i messaggi», trovata via IMAP perché il nome è
  localizzato). Contiene ogni messaggio una volta sola; le etichette non si copiano.
- **Calendari con link ICS** (Gmail «indirizzo segreto in formato iCal», Outlook «pubblica calendario»): scaricati così come
  sono.
- `exclude`: cartelle di posta da saltare (per esempio `Junk`).
- Un messaggio cancellato sul server resta nella Maildir con il flag `T` (cestinato): iCloud Dashboard lo segnala come «non più
  sul server».

## Frequenza

- Posta ogni `PIM_MAIL_INTERVAL` secondi (900).
- Calendari e contatti ogni `PIM_DAV_INTERVAL` secondi (3600).
- «Sincronizza ora» nella dashboard crea `/config/pim-run-now` e fa partire subito tutto.

Durante il giro lo stato dell'account in `pim-status.json` è «in corso» (dalla 0.2.4), e alla fine contiene l'esito.
