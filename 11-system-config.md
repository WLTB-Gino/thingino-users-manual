## Configuration Files

| File | Purpose |
|------|---------|
| `/etc/thingino.json` | Image configuration (set at build/flash time: camera profile, defaults) |
| `/etc/thingino.user.json` | Your runtime changes (`jct set`, Web UI saves) -- this file wins on conflicts |
| `/etc/prudynt.json` | Prudynt streamer config (streams, OSD, video) |
| `/etc/rc.local` | Custom startup commands |
| `/etc/init.d/S*` | Init scripts |

Current builds split the main config into two layers: the image config ships in `/etc/thingino.json`, and anything you change at runtime (Web UI saves, `jct`/`jsonctl set`) is written to `/etc/thingino.user.json`, which is applied over the image config on boot. Practical effect: firmware upgrades can refresh the shipped defaults in `/etc/thingino.json` without touching your personal overrides in `/etc/thingino.user.json`. Cameras upgraded from a pre-split build migrate automatically: at boot the existing runtime overrides are moved from the old single file into `/etc/thingino.user.json`, so nothing is lost and no manual step is needed.

## JCT (JSON Configuration Tool)

`jct` is the CLI tool for editing JSON configuration:

```sh
# Read a value
jct /etc/thingino.json get ha.enabled

# Set a value
jct /etc/thingino.json set ha.enabled true

# Delete a key
jct /etc/thingino.json delete ha.enable_reboot
```

## GPIO Configuration

GPIO pins for SD card power and WiFi modules are configured in `/etc/thingino.json` under `gpio.mmc_power` and `gpio.wlan`. Supports legacy strings, single objects, or ordered arrays:

```json
"gpio": {
    "wlan": [
        { "pin": 47, "state": 1 },
        { "pin": 47, "action": "toggle" }
    ]
}
```

`gpio.speaker` sets the speaker amp enable pin (pin number or object form) and is read at build time -- it feeds the gpio-userkeys module config and the U-Boot device tree, so changing it requires a rebuild rather than a runtime `jct` edit.

**Finding pins:** the `gpio scan` command sweeps every free pin as an input and reports which ones change state -- handy when populating `gpio.mmc_power` or `gpio.wlan` on an undocumented board. Pins 55, 56 and pins referenced in `/etc/web.conf` are skipped automatically; `gpio scan 12 13` additionally leaves pins 12 and 13 alone.

## Sysctl Drop-Ins

Custom kernel parameters belong in drop-in files under `/etc/sysctl.d/` -- any `*.conf` file there is applied at boot by the `S00sysctl` boot script (sysctl keys use dot-separated names, one `key = value` pair per line, for example `net.ipv4.tcp_syncookies = 1`). The main `/etc/sysctl.conf` is applied first, then the drop-ins. This is the supported place for tuning networking or VM behavior; changes made directly with `sysctl -w` at runtime are lost on reboot unless also added as a drop-in.

The firmware itself ships one of these drop-ins: on 7.x-kernel builds, `/etc/sysctl.d/10-vm.conf` sets `vm.watermark_boost_factor = 0`. The kernel otherwise raises its memory reserve by 4 MB each time an allocation crosses a memory-block type boundary; a small camera only has a few blocks, so the boost repeated about 14 times a second and eventually evicted the camera's own programs from RAM (stream stalls, snapshots timing out -- see [Troubleshooting](13-troubleshooting.md#stalls-on-low-ram-7x-kernel)). Turning the boost off fixed both. 3.10 and 4.4 kernels have no such boost, so the file only exists on 7.x builds.

The same drop-in also sets `vm.percpu_pagelist_high_fraction = 200` on 7.x builds. Each CPU by default hoards up to 1/16 of total RAM as private free pages -- several hundred kilobytes on a 32 MB camera -- that nothing else can use. Raising the fraction shrinks that per-CPU cache to a few kilobytes and returns the rest to the shared pool.

## Hostname

The hostname suffix is derived at boot from the SoC serial number, which current builds read from the chip's eFuse ID (printed in hexadecimal by `soc -s`, with the MAC address as salt fallback on a chip that has no ID). Earlier builds joined unrelated fuse words in decimal; if you relied on the old decimal string, note the format changed. The suffix is never regenerated from a later MAC change. A custom hostname set via `conf s hostname` is stored in the provisioning key/value store and applied on boot.

Changes to configuration files persist across reboots. The overlay partition is limited in size -- use SD card or NFS for large files. The SSH shell banner displays overlay usage statistics, so you can see at a glance how much overlay space is consumed.

## OverlayFS Layers

- **`overlay/`** (build-time) -- Replaces files in the read-only rootfs
- **`user/common/overlay/`** -- Writable partition, persists user changes
- **`user/<camera>/overlay/`** -- Camera-specific user overlay

## DHCP Timezone

Thingino automatically receives timezone from DHCP Option 101 and NTP server from DHCP Option 42. DHCP can deliver timezone names with underscores, and the camera maps underscores to spaces so the zone resolves instead of falling back to UTC.

**Apply on save:** changes to the NTP server and remote syslog settings in the Web UI now take effect immediately on Save -- no reboot required. The UI also reports when a service restart fails, and it compares the effective running settings so you can tell whether a Save actually applied.

**No NTP? Use the browser clock:** the Settings page's *Synchronize time* button asks the camera's NTP server first and falls back to your browser's clock when NTP cannot be reached. This works on a camera with no network route out (ciao/Prudynt builds from December 2026 on): open the Web UI from a device whose clock is correct and click the button instead of typing a date. AP/portal mode is detected automatically -- on older builds the button only worked in portal mode and failed with "Synchronization failed" on an offline camera otherwise.

## Sysupgrade Config Backup

The `sysupgrade` full-upgrade config backup (see [Firmware Updates](12-firmware-updates.md#config-backup)) now also snapshots two more settings files on master builds: `/etc/wpa_supplicant.conf` (your saved Wi-Fi credentials) and `/etc/onvif.archive.tar.gz` (the ONVIF profiles archive). Run `cfg-backup restore` after the reboot to put them back, or let the automatic `S37cfg-autorestore` first-boot restore handle it.

---

<- [Previous: PTZ (Pan-Tilt-Zoom)](10-ptz.md) | [Next: Firmware Updates](12-firmware-updates.md) ->
