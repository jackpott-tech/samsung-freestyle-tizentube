# Samsung The Freestyle (1st gen) – TizenTube guide (Tizen 6.5)

Replacing the stock YouTube app on the **Samsung The Freestyle** (`SP-LSP3BLAXXE`, Tizen 6.5.0) with **TizenTube** — as a standalone package in proxy mode, no Samsung partner certificate, no `Host PC IP` change.

> Unofficial community guide. **TizenTube** is by **reisxd** — official project and releases: [reisxd/TizenTube](https://github.com/reisxd/TizenTube) (GPL-3.0). [reisxd/TizenBrew](https://github.com/reisxd/TizenBrew) (GPL-3.0) is covered only as the alternative we tested. Use at your own risk.

**Tested with:** TizenTube 2.1.1 (`TizenTubeCobalt.wgt`), app `xvvl3S1TT1.TizenTubeStandalone`, Tizen 6.5.0 / firmware `T-KSU2EPWWC-1722.0`, Vetro 0.7.9 (for disabling stock YouTube).

## TL;DR

- Install `TizenTubeCobalt.wgt` as a local file with Apps2Samsung `--tizen-cert public`.
- When `Host PC IP` is your PC (default), TizenTube uses **proxy mode**: service listens on `127.0.0.1:8100` and `0.0.0.0:8101`, the web view loads YouTube TV through it. No `127.0.0.1` host IP needed.
- Disable stock YouTube with Vetro quick group `app-youtube`.
- TizenBrew is not needed (needs Host PC IP `127.0.0.1` and collides with Tailscale's log port 8081).

## In this repo

1. [Prerequisites & signing](docs/01-prerequisites.md)
2. [Install TizenTube & proxy mode](docs/02-install-and-proxy-mode.md)
3. [Replace stock YouTube](docs/03-replace-youtube.md)
4. [Why not TizenBrew (and the port 8081 conflict)](docs/04-tizenbrew-alternative.md)
5. [Troubleshooting](docs/05-troubleshooting.md)

## Guide series

This is one of four focused guides for the **Samsung The Freestyle (1st gen)**:

- https://github.com/jackpott-tech/samsung-freestyle-vetro — Vetro, root, API, debloat
- https://github.com/jackpott-tech/samsung-freestyle-tailscale-jellyfin — Tailscale + Jellyfin
- https://github.com/jackpott-tech/samsung-freestyle-tizentube — TizenTube instead of stock YouTube
- https://github.com/jackpott-tech/samsung-freestyle-cleanframe — CleanFrame home screen & Mediatheken

## Credits

- **TizenTube** — [reisxd/TizenTube](https://github.com/reisxd/TizenTube) (GPL-3.0)
- **TizenBrew** — [reisxd/TizenBrew](https://github.com/reisxd/TizenBrew) (GPL-3.0)
- **Vetro** — [andrearicci93/vetro](https://github.com/andrearicci93/vetro) (MIT)
- **Apps2Samsung** — [Apps2Samsung/Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung) (GPL-3.0)

See [CREDITS.md](CREDITS.md). Documentation under MIT ([LICENSE](LICENSE)). No affiliation with Samsung or the app authors.
