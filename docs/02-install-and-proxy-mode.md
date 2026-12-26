# Install TizenTube & proxy mode

```bash
apps2samsung-cli install ./TizenTubeCobalt.wgt --tv <TV_IP> --tizen-cert public --yes
```

- The TV accepts the `Tizen - Public` signature. (A Tizen SDK *partner* certificate is rejected with `Invalid certificate chain`; upstream asks for a Samsung-account Partner certificate, which this route avoids.)
- Open **TizenTube** once. The first start takes a few seconds: its service generates a CA (`/home/owner/share/tizentube-ca.crt`) and prepares `/home/owner/share/tizentube-content`.
- The app launches its own service when opened; no reboot is needed.

TizenTube picks its transport at runtime:

- If the TV's own SDB daemon is reachable on loopback (i.e. **Host PC IP = 127.0.0.1**), it can use the debugger-injection mode.
- Otherwise — the default when Host PC IP points at your PC — it uses **proxy mode**: the service listens on `127.0.0.1:8100` (web UI/DIAL) and `0.0.0.0:8101` (HTTP proxy), and the app's web view loads the YouTube TV page through that local proxy, with the TizenTube script (ad removal, SponsorBlock, etc.) served from it.

So **no `127.0.0.1` host IP change is required** for TizenTube. You can check the listeners from a root shell via `/proc/net/tcp` (8100 = `1FA4`, 8101 = `1FA5`).
