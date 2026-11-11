# Updates

## New versions of mandarons/icloud-drive

The **"Nuove versioni di iclouddr"** workflow (`.github/workflows/upstream.yml`) runs every Monday at 06:00 UTC:

1. reads the version in `Dockerfile` and the latest `X.Y.Z` version published on Docker Hub;
2. if they differ, tries to build the image on top of the new version, without publishing it;
3. opens an issue "iclouddr X.Y.Z disponibile (ora …)" with the build result and a link to the release notes.

Nothing updates by itself. To update:

1. read the release notes of [mandarons/icloud-docker](https://github.com/mandarons/icloud-docker/releases), especially if
   `sync_drive`, `sync_photos` or `_sync_albums_by_configuration` are renamed: the list hook (0.2.9) relies on them;
2. change `BASE` in the `Dockerfile` to the new tag **and its digest**;
3. if the image's Python version changes, update the `sitecustomize.py` path (`/usr/local/lib/python3.14/…`);
4. publish a `vX.Y.Z` tag (see below);
5. install it on one container only, check the logs for a full Drive, Photos and PIM run and that `elenco-icloud-*.json.gz`
   is refreshed, then move on to the others.

## Publishing a version of this image

The **"Immagine Docker"** workflow (`.github/workflows/docker.yml`) builds and pushes to GHCR on every push to `main` (tags
`latest` and `sha-…`) and on every `v*` tag (tag `X.Y.Z`). `linux/amd64` only, like the base image.

```bash
git tag v0.2.10 && git push origin v0.2.10
```

Unraid templates always use the exact version (`ghcr.io/sidimam/iclouddr:0.2.10`), never `latest`: a push never changes the
containers unless you decide so.

## Rolling back

Put the previous tag back in the template and apply: data and the session in `/config` are not touched.

## Testing locally

The image is amd64 only: on an Apple Silicon Mac it is easier to test it directly on the NAS, with a test container and a
writable temporary `/config` folder. `PIM_ONCE=1` runs the PIM once and exits.
