# Aggiornamenti

## Nuove versioni di mandarons/icloud-drive

Il workflow **«Nuove versioni di iclouddr»** (`.github/workflows/upstream.yml`) gira ogni lunedì alle 06:00 UTC:

1. legge la versione in `Dockerfile` e l'ultima versione `X.Y.Z` pubblicata su Docker Hub;
2. se sono diverse, prova a costruire l'immagine sopra la versione nuova, senza pubblicarla;
3. apre una issue «iclouddr X.Y.Z disponibile (ora …)» con l'esito della costruzione e il link alle note della versione.

Niente si aggiorna da solo. Per aggiornare:

1. leggere le note della versione di [mandarons/icloud-docker](https://github.com/mandarons/icloud-docker/releases),
   soprattutto se cambiano i nomi di `sync_drive`, `sync_photos` o `_sync_albums_by_configuration`: l'aggancio dell'elenco
   (0.2.9) li usa;
2. cambiare `BASE` nel `Dockerfile` con il nuovo tag **e il suo digest**;
3. se cambia la versione di Python dell'immagine, aggiornare il percorso di `sitecustomize.py` (`/usr/local/lib/python3.14/…`);
4. pubblicare un tag `vX.Y.Z` (vedi sotto);
5. installarlo su un solo container, controllare nei log un giro completo di Drive, Foto e PIM e che si aggiornino
   `elenco-icloud-*.json.gz`, poi passare agli altri.

## Pubblicare una versione di questa immagine

Il workflow **«Immagine Docker»** (`.github/workflows/docker.yml`) costruisce e pubblica su GHCR a ogni push su `main` (tag
`latest` e `sha-…`) e a ogni tag `v*` (tag `X.Y.Z`). Solo `linux/amd64`, come l'immagine di partenza.

```bash
git tag v0.2.10 && git push origin v0.2.10
```

Nei template di Unraid si usa sempre la versione precisa (`ghcr.io/sidimam/iclouddr:0.2.10`), mai `latest`: così un push non
cambia i container senza che lo si decida.

## Tornare indietro

Basta rimettere nel template il tag precedente e applicare: i dati e la sessione in `/config` non si toccano.

## Provare in locale

L'immagine è solo amd64: sul Mac con Apple Silicon conviene provarla direttamente sul NAS, con un container di prova e una
cartella `/config` temporanea scrivibile. `PIM_ONCE=1` fa un solo giro del PIM e termina.
