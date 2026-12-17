# Troubleshooting

## The Apple session expired

The logs show a request for a two-factor code or authentication errors, in iclouddr and in the PIM. Renew it from iCloud
Dashboard (`#<user> auth` and then `#<user> 123456` to the Telegram bot, or "Send code" on the web page). The PIM uses the same
session: it does not need a separate renewal.

## Renewing the session sends no code: "Failed to initiate srp authentication" (503)

Apple sometimes answers one account's sign-in with 503 "Service Temporarily Unavailable" for hours or days, while the other
accounts on the same IP sign in normally (seen on 16-17/12/2026). It is not a password problem. Up to 0.4.6 icloudpy's
`icloud` CLI deleted the stored password at that point and waited at "Enter iCloud password", so iCloud Control's "Renew"
never got a code. Since 0.4.7 the password stays, the CLI exits with 75 and the container retries on its own, every 30 min
then up to every 6 hours (`accesso-apple.json`). Wait and renew later. If the password was already deleted by an older
version, iCloud Control 3.57 says so ("the container has no Apple ID password"): enter it again with "Update password".

**If the 503 never ends** (from 2026-12-11): Apple started requiring the `X-Apple-Frame-Id` header on `signin/init`
and answers 503 without it, so only accounts that must sign in again are hit. Update to 0.4.9 or later, which sends it,
then enter the password with "Update password" if it is missing: the 2FA code arrives on the person's devices.

## Apple emails "your Apple Account was used to sign in to iCloud via a web browser" every night

Up to 0.4.5 the notes and reminders run started again on every container start, and Appdata Backup restarts the containers
every night. With a valid session pyicloud reuses it and Apple sends nothing; with an expired session it signs in again with
the token, Apple asks for 2FA and emails the person. Since 0.4.6 the run waits for its usual time after a restart and, with an
expired session, stops until the session is renewed from iCloud Control. Renew the session: the email stops and Drive and
Photos start syncing again.

## The container reads an empty configuration

`ENV_CONFIG_FILE_PATH=/config/config.yaml` is missing: without it mandarons reads `/app/config.yaml`, which is empty.

## The iCloud Drive run looks stuck

An account with many folders (around 8,500) takes almost an hour just to list them, waiting on Apple for each request: that is
normal, and CPU stays low. A run that is really stuck stays on the **same** request.

- Since 0.2.5 every request has a time limit (`ICLOUDDR_HTTP_TIMEOUT`), and since 0.2.8 also an overall deadline for the
  response headers (`ICLOUDDR_HTTP_DEADLINE`, 300 s): a trickling response is closed and retried.
- To see where it is waiting, `unraid/stackdump.py` samples every thread of the process with `sys.remote_exec`
  (Python 3.14) without stopping it, and writes the call chains waiting on the network to `/tmp/stack2.txt`:

  ```bash
  docker cp unraid/stackdump.py iclouddr-<user>:/tmp/stackdump.py
  docker exec iclouddr-<user> python3 -c "import sys; sys.remote_exec(<PID of main.py>, '/tmp/stackdump.py')"
  docker exec iclouddr-<user> cat /tmp/stack2.txt
  ```

  Repeat every 15 seconds for a few minutes: a different folder each time means the run is progressing; the same connection
  every time means it is stuck.
- iCloud Control restarts stuck runs on its own (network and CPU idle for 10 minutes, at most 3 times in 6 hours).

## A folder is downloaded again on every run

This happens when iCloud has a folder that changes all the time (for example a work folder synced from a Mac). Add it to
`drive.ignore` in `make_config.py` and regenerate `config.yaml`.

## Missing notes

Password-protected notes cannot be read: they only appear in `Note/indice.json`. Notes shared with the person by others do not
appear (CloudKit shared database).

## Outlook account refused

Since 2024 Outlook.com only accepts OAuth. For calendars, use the ICS link published by Outlook.

## Permission denied on the share

PIM exports use modes `777`/`666` since 0.1.1. For older files: `chmod -R a+rwX` on the folder.

## The PIM stopped

The logs show "il modulo PIM è terminato, riparte tra 60 s". It restarts by itself; the error is in `/config/pim-status.json`
(`error`). Drive and Photos are not affected.

## NAS busy and Immich full of "duplicate key … asset_ownerId_libraryId_checksum_idx" after recreating a container

Before 0.2.11 the original entrypoint ran `chown -R abc:abc /icloud` whenever the container was created from scratch
(the `/icloud` folder inside a new container belongs to root). The chown went through every mount, so every photo got a new
ctime and Immich's library watcher queued one `LibrarySyncFiles` job per file; each one fails because the asset already
exists. Nothing is lost, but the NAS stays busy until the queue drains. Fix: update to 0.2.11 or later. To drain the queue
at once: Immich → Administration → Jobs → Library → Clear (or `PUT /api/jobs/library {"command":"empty"}`), then scan the
libraries so real new photos are imported.

## A Gmail account with contacts only stays "pending"

Before 0.2.12 there was no CardDAV address for Gmail: the run logged `Gmail - …: contatti {'when': …, 'seconds': 0, 'ok': True}`
without a count and no `<person>/Gmail` folder appeared. Update to 0.2.12 or later and press "Sync now": the contacts land in
`<person>/Gmail/Contatti/default/`.

## Mail stopped with "far side box … cannot be opened anymore"

A mail folder was moved, renamed or deleted in iCloud, and the local copy still had it. Before 0.2.13 mbsync stopped on every
run (and the error also stopped the account's contacts). Update to 0.2.13 or later: only the folders the server has now are
synced, and the old local folder stays as an archive. Nothing has to be deleted by hand.

## Appdata Backup says the container "did not stop"

Up to 0.2.14 every `docker stop` took 10 seconds and ended in a kill (exit 137), because the PID 1 shell ignored SIGTERM. If
the stop arrived while a run was starting, the kill could take longer than Appdata Backup waits: the container was not
backed up and was left stopped. Update to 0.2.15 or later (stop in under a second, exit 143). Until then, start the container
again by hand after such an alert.
