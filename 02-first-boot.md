## Provisioning

On first boot, the camera creates a WiFi access point for provisioning. Connect to it and follow the setup wizard to configure your WiFi credentials and hostname.

Cameras with Bluetooth can also be provisioned over the wire-free **Improv** protocol from ESPHome-based tools (recent builds): the camera advertises over BLE, the phone/laptop app sends it WiFi credentials over a GATT session, and `wlan configure` applies them. The Improv implementation was rewritten in C on the NimBLE stack, so it no longer drags C++ runtime into the image -- smaller builds, and Bluetooth-proxy builds keep working. Verified on ATBM6012BX cameras; requires a build with the Bluetooth package selected.

### Pre-configuring WiFi Without the Wizard

If you prefer to set up WiFi before the camera even boots, place a `runonce.sh` script on the SD card root:

```sh
#!/bin/sh
wlan configure "YourNetwork" "YourPassword"
```

The camera runs this script once on boot, configures WiFi, then deletes it.

During provisioning, the setup portal pre-scans for WiFi networks before bringing up its own access point, so the network list you see is a real scan of your environment (not a stale cache). If the scan times out, the portal falls back to a manual SSID entry.

Wired cameras on recent stable builds also bring the Ethernet interface up while in provisioning mode, and if the wired DHCP lease is slow to arrive, the camera keeps listening for it in the background for about a minute: once a lease lands the portal shuts down and the camera serves its UI over the wire -- you do not need to re-provision over the hotspot just because the lease came late.

If the camera never broadcasts its setup hotspot on first boot, a stale `wpa_supplicant.conf` may be the culprit: on mt7601u cameras the portal's AP settings can end up in the persistent WiFi config, so the camera skips provisioning entirely. Re-flash or factory-reset to get the portal back. On cameras whose Wi-Fi module needs a boot-hold (power enable) before the driver loads, current builds also keep the module powered through the start-up sequence so the radio comes up reliably -- a camera that once showed up without Wi-Fi after a power cycle gets fixed by flashing a current build.

## Accessing the Camera

After provisioning, access the camera via:

- **Hostname**: `http://hostname.local`
- **IP address**: `http://192.168.1.100` (replace with your camera's IP)

## Default Credentials

The default `thingino`/`thingino` credentials are used for **streamer and ONVIF connections** (RTSP, ONVIF). The username and password you set during **provisioning** are used for the **Web UI and SSH**.

Note: the Web UI only accepts logins from the root account -- the `thingino` service account cannot open a web session, even with correct credentials.

You can change both the root (SSH) password and the streaming user password from the Web UI **Settings** page.

## Time and Date

Thingino syncs time via NTP. The NTP server and timezone can be configured automatically through DHCP:

- **NTP server** -- DHCP Option 42
- **Timezone** -- DHCP Option 101 (IANA TZ database name, e.g., `America/New_York`)

To set the timezone manually on the camera:

```sh
# Set by name
tzselect -n "America/New_York"

# Or use interactive mode
tzselect -i
```

If your zone is missing from the camera's built-in list, you can define it as a raw POSIX string instead -- see [Time and Timezone](04-networking.md#time-and-timezone) in the Networking chapter.

## Factory Reset

If you need to start over -- wrong WiFi credentials, misconfigured settings -- a factory reset wipes everything and returns the camera to provisioning mode:

1. **Hold down the camera's button** (the same button used for provisioning)
2. **Plug in power** while continuing to hold the button
3. **Keep holding for 5 seconds** after power is applied, then release
4. The camera erases all configuration data and boots back into provisioning mode

> **Warning:** Do not interrupt the reset process. Let it complete fully or you risk bricking the camera.

This is the fastest way to recover from incorrect WiFi credentials without needing network access.

### Factory reset internals

Factory reset is safe on current builds:

- `firstboot -e` clears provisioning keys only instead of erasing the whole U-Boot environment. (Erasing the env would make U-Boot boot its built-in defaults, including `bootcmd=bootp`, and lose the `mtdparts` that sysupgrade wrote, so the next boot could no longer load the kernel.)
- The Web UI's factory-reset page wipes the overlay via `firstboot -e` instead of erasing `/dev/mtd2`, which is actually the config backup partition -- a web-triggered reset does not destroy your settings backup.
- Factory reset also erases the config backup tarball (`firstboot -e` clears the backup along with the provisioning keys, and its help text documents this). A reset gives you a genuinely clean start -- it cannot be undone by the auto-restore script bringing the old settings back.

## Shell Access

SSH (Dropbear) is available for command-line access:

```sh
ssh root@hostname.local
```

Thingino cameras do **not** have an SFTP server. When copying files with `scp`, add the `-O` flag if your OpenSSH client is version 9.0 or newer:

```sh
scp -O file.txt root@hostname.local:/tmp/
```

Without `-O`, OpenSSH defaults to the SFTP protocol and the transfer will fail.

**Offline voice announcements (starchy):** builds with the optional `thingino-starchy` package (needs audio support) can speak `tell` announcements without any internet connection -- the camera generates the speech itself. `tell "%ip"` now announces the IP address even when the camera is offline, and the time announcement is a friendlier spoken format ("Wednesday, December 31, 03:30 PM"). Two voices ship: **Kanti Tiny** (default, ~260 KB of flash) and **Micro-Voca** (~2.5 MB of flash, better with rare words). The small Kanti Tiny voice keeps improving with each release: recent versions read names (Max), dates, timers and ranges with units, minus temperatures and web addresses correctly, and no longer leave a faint noise after a line without a full stop -- if spoken dates or names came out garbled on your build, update the firmware. Without the package, announcements keep needing internet as described above.

## Voice Announcements

Cameras with a speaker can talk: press-and-hold events, configuration-portal announcements and status messages are spoken through canned voice clips (`tell` voice announcements). You may hear these during setup, when the configuration portal opens, or from the physical setup button.

If the camera has no internet access, voice announcements are unavailable; newer builds (November 2026) say so audibly with a dedicated "voice announcements need internet access" clip instead of staying silent. If your camera unexpectedly plays this clip, check that it has a working route to the internet -- announcements download or resolve what they need online before speaking.

---

<- [Previous: Overview](01-overview.md) | [Next: Web UI](03-web-ui.md) ->
