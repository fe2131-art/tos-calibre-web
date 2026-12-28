# calibre-web for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for calibre-web 0.6.28,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/janeczku/calibre-web
Help / documentation: https://github.com/linuxserver/docker-calibre-web
Source repository: https://github.com/fe2131-art/tos-calibre-web
Publisher: fe2131-art

## Package contents

The submitted package (`calibreweb-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `calibreweb-fe2131art.lang`, `calibreweb-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-calibre-web#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-calibre-web (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry. The self-updater contacts api.github.com only when an admin triggers an update check in the admin UI; it never runs automatically. Metadata providers, Google Drive, Kobo sync and OAuth connect only when you configure or use them. It runs as a non-root user (1000:1000). The admin password is randomly generated on first start into /config/calibre-web-admin-password.txt (mode 600); the default admin/admin123 never remains. Only the Web UI port is published (19726). The web UI is plain HTTP; keep the port on a trusted LAN only. Ebook conversion needs the optional Calibre layer (not included).

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry. The self-updater contacts api.github.com only when an admin triggers an update check in the admin UI; it never runs automatically. Metadata providers, Google Drive, Kobo sync and OAuth connect only when you configure or use them. It runs as a non-root user (1000:1000). The admin password is randomly generated on first start into /config/calibre-web-admin-password.txt (mode 600); the default admin/admin123 never remains. Only the Web UI port is published (19726). The web UI is plain HTTP; keep the port on a trusted LAN only. Ebook conversion needs the optional Calibre layer (not included).
