# dongie-ims (OpenWrt package)

Userspace VoWiFi / VoLTE IMS daemon for MSM8916 sticks whose modem firmware
lacks native VoLTE support (e.g. HMUF02-V5, UFI001B, UZ801).

## Licensing

`msm8916-openwrt` is `GPL-2.0-only`, while `dongie-ims` (and `ims-go`) is
`GPL-3.0-only`. This package keeps them cleanly separated: `dongie-ims` is built
and shipped as a standalone binary with `PKG_LICENSE:=GPL-3.0-only`, and nothing
in the GPL-2.0 tree links against it — interaction happens strictly over its
local unix domain socket (`/var/run/dongie-ims/api.sock`).

## Quick start (VoWiFi)

Disabled by default (`option enabled '0'`). To enable VoWiFi:

```sh
uci set dongie-ims.main.enabled='1'
uci set dongie-ims.main.mode='vowifi'
uci commit dongie-ims
/etc/init.d/dongie-ims enable
/etc/init.d/dongie-ims start
```

Check status via the unix socket:

```sh
curl --unix-socket /var/run/dongie-ims/api.sock http://localhost/v1/status
```

## OpenWrt-specific notes

- **Persistent state:** On OpenWrt `/var` is a symlink to `/tmp` (`tmpfs`). The
  init script therefore stores `-state-dir`, `-mode-file`, voicemail settings,
  greeting, and SIP phone-app settings (`-sip-file`) under `/etc/dongie-ims` on
  the persistent overlay so SIM guard state, mode, and SIP config survive reboots.
- **Carrier overrides:** A reference copy of upstream's `carriers.json` is
  installed at `/usr/share/dongie-ims/carriers.json`. Drop a custom copy at
  `/etc/dongie-ims/carriers.json` (or set `option carriers` in UCI) to override
  built-in profiles.
- **Memory tuning:** Runs under `procd` with `GOMEMLIMIT=40MiB GOGC=50` and
  `respawn 3600 5 0` (~20–22 MB steady-state RSS on a 512 MB stick).
- **Coexistence with `ufi-voice` / `imsdcm`:** Both stacks register the same
  IMS identity and compete for the `ims` PDN. The init script refuses to start
  if `/etc/init.d/imsdcm` is enabled or running (override with
  `option allow_coexist '1'` only for debugging).
- **VoLTE (`mode='volte'`):** Requires carrier provisioning for the `ims` APN
  and `dongie-ims`'s `DATA6_CNTL` → `wwan1` path. On OpenWrt there is no udev
  and ModemManager does not enumerate `rpmsg` endpoints today, so no MM ignore
  rule is needed. For IPv6-only `ims` APNs (e.g. Digi ES), universal 3GPP
  defaults, and Ericsson MTAS SDP fixes, see upstream PRs
  `derpyspike/dongie-ims#3`, `#6`, and `#7`.
