## WiFi

WiFi credentials are stored in `/etc/wpa_supplicant.conf`, not in JSON config. To reconfigure:

```sh
# Non-interactively (positional args, no flags)
wlan configure "YourNetwork" "YourPassword"

# Interactive wizard
wlan setup

# Remove stored credentials
wlan reset
```

A reboot is required after changing WiFi credentials.

Multiple saved networks are supported and tried automatically: if a connection attempt on one network fails, current builds move on to the next saved network or start a fresh scan instead of stalling on the failed one.

For security, the network page never shows the stored WiFi password: the field is always blank and the password is never sent back to the browser. Leave the field empty to keep the current password; type a new one only when you want to change it.

### Pre-configuring WiFi via SD Card

Place a `runonce.sh` script on the SD card root:

```sh
#!/bin/sh
wlan configure "YourNetwork" "YourPassword"
```

The camera runs it once on boot, then deletes it.

### WiFi Disconnect Reason Codes

If WiFi drops, check the log for WPA-supplicant reason codes. Common ones:

| Code | Meaning |
|------|---------|
| 4 | Disassociated due to inactivity |
| 7 | Class 3 frame from non-associated station |
| 15 | 4-way handshake timeout |
| 71 | Disassociated due to poor RSSI |

Full reference: [WiFi Reason Codes](https://github.com/themactep/thingino-firmware/blob/master/docs/wifi.md)

## Network Watchdog (netwatch)

Ciao builds include an optional **network watchdog** that can reboot the camera when it loses connectivity: every 30 seconds it pings the network gateway, and after 3 consecutive failures it reboots the camera. A hardware watchdog backs the mechanism up, so even a completely wedged network stack cannot block the recovery reboot.

The watchdog is **opt-in** -- it does not arm by default, so a marginal Wi-Fi link cannot turn into a reboot loop unless you enable it. Enable it under **Settings -> Network** or in the config:

```sh
jct /etc/thingino.json set netwatch.enabled true
```

Arm/check/reboot decisions are logged -- when diagnosing a flaky link, look for the `netwatch` tag in `logread`.

Keys: `netwatch.enabled` (default `false`), `netwatch.fail_count` (default `3`), `netwatch.interval` (default `30` seconds).

## Ethernet (Wired)

Wired Ethernet is plug-and-play on devices with an Ethernet port. The MAC address is automatically derived from the SoC serial number.

The cable monitor is also plug-and-play: it starts with the interface and notices a cable plugged in (or absent) at any time, including a link that was already down at boot and even when the interface itself failed to come up. On some older builds a camera that booted with no cable attached never started its DHCP client until the interface bounced -- if a wired camera only got its address after a reboot, update the firmware.

## Time and Timezone

**timectl** is the single entry point for clock, timezone, and NTP configuration:

```sh
timectl set-timezone "Europe/Berlin"
timectl pin-timezone        # disable automatic timezone from DHCP
timectl unpin-timezone      # re-enable automatic timezone
```

All time-related paths (Web UI, WiFi portal, `tzselect`, and the DHCP client scripts) route through `timectl`. The old `dhcp.ignore_timezone` setting is migrated automatically. Docs: `docs/timezone.md` in the firmware repo.

### Custom Time Zones

The timezone list the camera ships with is frozen at build time, so a zone introduced or renamed after your firmware was built cannot be selected by name. For that case you can add a custom zone as a raw POSIX string (like `EST5EDT,M3.2.0,M11.1.0`):

- **Web UI**: on the timezone page, use the add/update form to store a custom entry and select it; unused custom entries can be removed (removal always asks for confirmation).
- **CLI**: `timectl set-timezone-custom "EST5EDT,M3.2.0,M11.1.0"` and `timectl remove-timezone-custom`.

Custom zones are stored in `/etc/tz.user.json`, which sits on top of the read-only built-in table -- a custom entry wins when it shares a name with a built-in one. The file is included in configuration backups, so your custom zones survive firmware upgrades.

## USB Ethernet

Thingino supports USB Ethernet adapters out of the box:

- **ASIX AX88772** -- Best compatibility (supported in both U-Boot and Linux)
- **CDC-Ethernet** -- Supported in Linux only
- **CDC-NCM** -- Modern adapters, higher throughput
- **Realtek RTL8152/8153** -- Common gigabit adapters (December 2026)
- **ASIX AX88179/178A** -- USB 3.0 gigabit adapters (December 2026)

Plug in the adapter and it should be recognized automatically. USB-host camera profiles build the Realtek and ASIX gigabit drivers alongside the CDC ones; on kernel 7.4 cameras the drivers load automatically when the adapter is plugged in.

## USB WiFi Dongles

**Ralink RT5370** USB WiFi dongles are supported on master builds. Useful as a replacement radio for cams with damaged internal WiFi or where you want to reposition the antenna.

**Seekwave SWT6621S / SV6160LITE** USB dongles are supported on master builds (driver added November 2026).

## mDNS / Bonjour Discovery

Thingino cameras advertise themselves on the local network via mDNS (Bonjour/Avahi). The service type is `_thingino._tcp`, broadcast on the camera's HTTP port.

This means you can discover cameras without knowing their IP address:
- **Linux**: `avahi-browse -rt _thingino._tcp`
- **macOS**: Use Bonjour Browser or Safari's Bonjour bookmarks
- **Home Assistant**: mDNS devices appear automatically in discovery

The camera's hostname (e.g., `ing-t31x-1234.local`) is also resolvable via mDNS.

The `_thingino._tcp` TXT record carries the camera's MAC address (`mac=` key) so discovery tools can identify the physical device, not just its hostname. The key updates automatically when a DHCP lease is bound or lost, and placeholder/unset MACs are skipped in favor of the next interface.

The mDNS daemon watches **all** network interfaces in client mode instead of pinning to the first up non-loopback one, so interfaces that come up later are picked up automatically. In AP/captive-portal mode the daemon still pins to a single interface so phones connecting to the camera's hotspot don't get a captive-portal login prompt pushed at them.

## SNMP

Thingino includes an optional **thingino-snmpd** package (mini-snmpd 2.0) for SNMP monitoring. When enabled at build time, it provides a WebUI plugin for configuration and exposes system metrics to SNMP managers.

## VPNs

Thingino supports VPN solutions for remote access:

**Tailscale** -- Available in custom builds (a [wiki page](https://github.com/themactep/thingino-firmware/wiki/VPN:-Tailscale) covers setup). The firmware now enables the TUN kernel module automatically, so the tunnel interface works without a manual kernel tweak on recent builds.

**WireGuard** -- Included by default in all releases
- **ZeroTier** -- Available in custom builds for cameras with 16MB flash. See the [ZeroTier wiki page](https://github.com/themactep/thingino-firmware/wiki/VPN:-Zerotier)

> **Note:** OpenVPN is not tested or promoted. Use WireGuard for VPN access.

### WiFi Roaming

On Realtek USB WiFi drivers (8188/8189/8192/8733/8812 families), disabling roaming in your build config is honored: layer-2 roaming is not compiled in for these builds, and roaming clients that hop between APs behave predictably.

## Ethernet / Wired Uplink

On cameras with a wired Ethernet port (or both wired and wireless uplinks), the network stack now prefers the wired interface whenever its link is up, and falls back to WiFi automatically when no wired uplink is present. Every wired interface is checked, not just `eth0`, so USB adapters and extra NICs behave the same. When a wired link exists but carries no actual uplink, the wireless connection is kept instead of being dropped.

**Static DNS:** setting DNS servers with the `static_dns` network option adds those servers only to interfaces in static-IP mode. DHCP-managed interfaces keep their automatically learned DNS servers.

---

<- [Previous: Web UI](03-web-ui.md) | [Next: Streaming and Video](05-streaming.md) ->
