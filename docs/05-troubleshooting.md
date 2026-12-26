# Troubleshooting

## TizenTube / TizenBrew

- **TizenTube black/blank for a few seconds** on first launch — the service is starting/generating its CA; the page reloads until `127.0.0.1:8100` answers.
- **TizenBrew: "Could not connect to the SDB Daemon…"** — TizenBrew needs Host PC IP `127.0.0.1` and a cold boot (its CDP injection talks to the TV's own `sdbd`).
- **TizenBrew UI never loads / no module starts** — its port 8081 is taken by the Tailscale log server (`0.0.0.0:8081`). Patch TizenBrew to a free port (see [docs/04-tizenbrew-alternative.md](04-tizenbrew-alternative.md)) or use standalone TizenTube.
- **`--tizen-cert partner` install fails with `Invalid certificate chain`** — the TV doesn't trust the SDK partner chain; Public works for the packages in this guide.
- **Partner-only apps** (e.g. official TizenTube Cobalt docs) — either use the Public-cert workaround above for TizenTube, or create a Samsung Partner certificate through Apps2Samsung with your Samsung account.

## General Tizen notes

- `sdb shell` on this TV returned no output; use Vetro's root `/exec` (or its dashboard) for shell access.
- Tizen's busybox has `curl` but no `wget`, `timeout`, `nc`. Use bash `read -t` and `/dev/tcp` for timeouts/network tests.
- A cold boot clears `/tmp`; persist anything you need at boot as a Vetro plugin or inside the app that needs it.
- Keep `Host PC IP` at your PC while installing with Apps2Samsung. Switching it to `127.0.0.1` (needed only by TizenBrew) stops PC-side SDB installs until you switch back.
