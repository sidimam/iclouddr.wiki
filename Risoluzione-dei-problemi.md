# Risoluzione dei problemi

## La sessione Apple è scaduta

Nei log: richiesta di codice a due fattori o errori di autenticazione, in iclouddr e nel PIM. Si rinnova da iCloud Dashboard
(`#<utente> auth` e poi `#<utente> 123456` sul bot Telegram, o «Invia codice» nella pagina web). Il PIM usa la stessa sessione:
non va rinnovato a parte.

## Il container legge una configurazione vuota

Manca `ENV_CONFIG_FILE_PATH=/config/config.yaml`: senza, mandarons legge `/app/config.yaml`, che è vuoto.

## Il giro di iCloud Drive sembra fermo

Un account con molte cartelle (circa 8.500) impiega quasi un'ora solo a elencarle, aspettando Apple a ogni richiesta: è
normale, e la CPU resta bassa. Un giro davvero appeso si riconosce perché resta sulla **stessa** richiesta.

- Dalla 0.2.5 ogni richiesta ha un'attesa massima (`ICLOUDDR_HTTP_TIMEOUT`), dalla 0.2.8 anche una scadenza complessiva per
  l'intestazione della risposta (`ICLOUDDR_HTTP_DEADLINE`, 300 s): una risposta che arriva a goccia viene chiusa e riprovata.
- Per vedere dove sta aspettando, `unraid/stackdump.py` campiona tutti i thread del processo con `sys.remote_exec`
  (Python 3.14) senza fermarlo e scrive le catene di chiamate in attesa di rete in `/tmp/stack2.txt`:

  ```bash
  docker cp unraid/stackdump.py iclouddr-<utente>:/tmp/stackdump.py
  docker exec iclouddr-<utente> python3 -c "import sys; sys.remote_exec(<PID di main.py>, '/tmp/stackdump.py')"
  docker exec iclouddr-<utente> cat /tmp/stack2.txt
  ```

  Ripetuto ogni 15 secondi per qualche minuto: se compare sempre una cartella diversa il giro procede, se compare sempre la
  stessa connessione è appeso.
- iCloud Dashboard riavvia da sola i giri appesi (rete e CPU ferme per 10 minuti, al massimo 3 volte in 6 ore).

## Una cartella viene riscaricata a ogni giro

Succede se su iCloud c'è una cartella che cambia di continuo (per esempio una cartella di lavoro sincronizzata dal Mac).
Aggiungerla a `drive.ignore` in `make_config.py` e rigenerare `config.yaml`.

## Note mancanti

Le note protette da password non si possono leggere: compaiono solo in `Note/indice.json`. Le note condivise da altri con la
persona non compaiono (database condiviso di CloudKit).

## Account Outlook rifiutato

Outlook.com dal 2024 accetta solo OAuth. Per i calendari usare il link ICS pubblicato da Outlook.

## Permessi negati sulla share

Le esportazioni del PIM hanno permessi `777`/`666` dalla 0.1.1. File più vecchi: `chmod -R a+rwX` sulla cartella.

## Il PIM si è fermato

Nei log: «il modulo PIM è terminato, riparte tra 60 s». Riparte da solo; l'errore è in `/config/pim-status.json` (`error`).
Drive e Foto non ne risentono.
