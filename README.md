# ferret for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for ferret 2026.12.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/ferret-project/ferret
Help / documentation: https://github.com/ferret-project/ferret
Source repository: https://github.com/fe2131-art/tos-ferret
Publisher: fe2131-art

## Package contents

The submitted package (`ferret-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `ferret-fe2131art.lang`, `ferret-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-ferret#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-ferret (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: as packaged, Ferret sends nothing to any third-party service by default. Barcode lookup (UPCitemdb), AI model servers, email/Apprise reminders, Apple Maps pictures, YouTube search, OIDC single sign-on and the optional lookup services (US CPSC/FDA recalls, Open Library, Open Food Facts, ECB exchange rates, endoflife.date, Bike Index, ENERGY STAR, iFixit, NHTSA, MusicBrainz, TCGdex/Scryfall and key-based collector services) are all off unless the server admin switches them on or saves a key in Settings; only then does Ferret send the barcode, ISBN, search words or item details those features need. Push reminders go through Apple, Google or Mozilla push services only to devices where a signed-in user turned them on in the installed app. Pasting a YouTube link embeds youtube-nocookie.com in the browser. There is no telemetry. The database, encrypted uploads, nightly backups and generated secrets stay in the app data folder only.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: as packaged, Ferret sends nothing to any third-party service by default. Barcode lookup (UPCitemdb), AI model servers, email/Apprise reminders, Apple Maps pictures, YouTube search, OIDC single sign-on and the optional lookup services (US CPSC/FDA recalls, Open Library, Open Food Facts, ECB exchange rates, endoflife.date, Bike Index, ENERGY STAR, iFixit, NHTSA, MusicBrainz, TCGdex/Scryfall and key-based collector services) are all off unless the server admin switches them on or saves a key in Settings; only then does Ferret send the barcode, ISBN, search words or item details those features need. Push reminders go through Apple, Google or Mozilla push services only to devices where a signed-in user turned them on in the installed app. Pasting a YouTube link embeds youtube-nocookie.com in the browser. There is no telemetry. The database, encrypted uploads, nightly backups and generated secrets stay in the app data folder only.
