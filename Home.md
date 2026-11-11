# iclouddr

A Docker image that copies **everything a person has in iCloud** to the home NAS (Unraid), read-only:

| What | From | Handled by |
|---|---|---|
| iCloud Drive | iCloud | [mandarons/icloud-drive](https://github.com/mandarons/icloud-docker), unchanged |
| Photos (personal library and shared library) | iCloud | mandarons/icloud-drive, unchanged |
| Notes and reminders | iCloud (CloudKit) | the **PIM** module in this repository |
| Mail, calendars and contacts | iCloud, Gmail, Outlook, any IMAP server | the PIM module (linked accounts) |

Nothing is ever written back to Apple or to the other services: it only downloads.

The image is `ghcr.io/sidimam/iclouddr:<version>` (`linux/amd64` only). It is managed by
[iCloud Dashboard](https://github.com/sidimam/icloud-dashboard), which creates the containers, renews the Apple session with the
two-factor code over Telegram, adds linked accounts and shows what is on the NAS and what is still in iCloud.

## Pages

- [[Architecture]]: how the image is built and why the original program stays untouched
- [[Installation on Unraid|Installation-on-Unraid]]: template, folders, first sign-in
- [[Configuration]]: the shared `config.yaml`, environment variables
- [[Output files|Output-files]]: what ends up on the NAS and in which files
- [[Mail, calendars and contacts|Mail-calendars-and-contacts]]: linked accounts
- [[Updates]]: new versions of mandarons/icloud-drive and of this image
- [[Troubleshooting]]
- [[Changelog]]

## In short

- The image starts from `mandarons/icloud-drive` **pinned by digest** and leaves its code and startup untouched.
- The PIM module is a separate process with its own Python environment: if it fails, Drive and Photos keep running.
- There is a single Apple session, iclouddr's: the PIM works on a copy and never asks for a second 2FA code.
- `sitecustomize.py` adds, without changing the original code, time limits on HTTP requests and (since 0.2.9) the list of
  what is present in iCloud.

Licensed BSD-3-Clause, like the base image (© 2021 Mandar Patil for mandarons/icloud-docker).
