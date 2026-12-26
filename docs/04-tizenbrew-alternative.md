# Why not TizenBrew?

[TizenBrew](https://github.com/reisxd/TizenBrew) (`TizenBrewStandalone-Old.wgt` v2.0.5 for Tizen 6.5) also installs with the Public certificate, but on this TV it has two hard requirements/pitfalls:

1. Its service talks to the TV's own `sdbd` at `127.0.0.1:26101` to enable the web inspector and inject the userscript — that only works with **Host PC IP = 127.0.0.1** (and a reboot). Otherwise it shows: *"Could not connect to the SDB Daemon. Are you sure you changed the Host PC IP to 127.0.0.1?"*
2. Its service binds `127.0.0.1:8081`, which collides with the **Tailscale app's log server on `0.0.0.0:8081`**. Node then fails to bind, the UI stays "service not connected" and no module ever launches. Patching the TizenBrew WGT (replace `app.listen(8081`, `127.0.0.1:8081/module/` and `ws://localhost:8081` with a free port such as 8092 in the service dist/bundles and UI bundles, drop the signature files, install with the same app id/Public cert) makes its UI/service connect, and `autoLaunchModule: "npm/@foxreis/tizentube"` in `/opt/usr/home/owner/share/tizenbrewConfig.json` auto-opens the module.

Because the standalone package works without any of that, the final setup uses standalone TizenTube and removes TizenBrew again (`Vetro POST /components/action {"appId":"xvvl3S1bvH.TizenBrewStandalone","action":"uninstall"}`).
