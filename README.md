# krill for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for krill v0.16.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/NLnetLabs/krill
Help / documentation: https://nlnetlabs.nl/projects/routing/krill/
Source repository: https://github.com/fe2131-art/tos-krill
Publisher: fe2131-art

## Package contents

The submitted package (`krill-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `krill-fe2131art.lang`, `krill-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-krill#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MPL-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-krill (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: Krill contacts nothing until you configure it; once you set up parent CAs or publishers it exchanges certificates and publication messages with the parent CA and publication server you configured over HTTPS (RFC 6492 and RFC 8181), and hostnames are resolved through your configured DNS resolver. The upstream RIPE RIS whois download for the BGP analyser (www.ris.ripe.net) is disabled in the seeded krill.conf (bgp_riswhois_enabled = false) unless you turn it on. It sends no analytics, telemetry or version checks. The web UI and API require the admin token generated on first start into data/krill.conf (mode 600, never printed to the log); only the Prometheus /metrics endpoint is unauthenticated, with CA and publisher details hidden. Krill serves HTTPS with a self-signed certificate generated on first start; keep port 19009 on a trusted LAN or behind your own reverse proxy or VPN and do not expose the admin UI to the internet.

## Licence

Upstream licence: MPL-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: Krill contacts nothing until you configure it; once you set up parent CAs or publishers it exchanges certificates and publication messages with the parent CA and publication server you configured over HTTPS (RFC 6492 and RFC 8181), and hostnames are resolved through your configured DNS resolver. The upstream RIPE RIS whois download for the BGP analyser (www.ris.ripe.net) is disabled in the seeded krill.conf (bgp_riswhois_enabled = false) unless you turn it on. It sends no analytics, telemetry or version checks. The web UI and API require the admin token generated on first start into data/krill.conf (mode 600, never printed to the log); only the Prometheus /metrics endpoint is unauthenticated, with CA and publisher details hidden. Krill serves HTTPS with a self-signed certificate generated on first start; keep port 19009 on a trusted LAN or behind your own reverse proxy or VPN and do not expose the admin UI to the internet.
