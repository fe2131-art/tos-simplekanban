# simplekanban for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for simplekanban 1.0.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/rouralberto/simple-kanban
Help / documentation: https://github.com/rouralberto/simple-kanban
Source repository: https://github.com/fe2131-art/tos-simplekanban
Publisher: fe2131-art

## Package contents

The submitted package (`simplekanban-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `simplekanban-fe2131art.lang`, `simplekanban-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-simplekanban#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-simplekanban (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: the app makes no external connection by default and has no telemetry (Next.js telemetry is disabled in the image). The optional WeKan importer is a command-line tool that is not run by this package; only if you run it yourself does it connect to the WeKan MongoDB you point it at. The database and attachments stay in the app data folder only. Root-start exemption: the upstream image has no entrypoint and no USER, so the wrapper must start as root to give /data to the node user (uid 1000), then drops privileges with setpriv; the app itself runs as uid 1000, not root

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: the app makes no external connection by default and has no telemetry (Next.js telemetry is disabled in the image). The optional WeKan importer is a command-line tool that is not run by this package; only if you run it yourself does it connect to the WeKan MongoDB you point it at. The database and attachments stay in the app data folder only.
