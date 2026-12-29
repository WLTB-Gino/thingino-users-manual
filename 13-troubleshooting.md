## Diagnostics

Generate a diagnostics report to share with support or attach to a bug report:

```sh
# Save to temp file (default)
thingino-diag

# Upload to tb.thingino.com (returns a shareable link)
thingino-diag -u

# Save to specific file
thingino-diag -o /mnt/mmc/diag.txt

# Upload and return JSON link
thingino-diag -j

# Force / skip consent prompt
thingino-diag -f

# Stream to stdout
thingino-diag -o -
```

Diagnostics output redacts sensitive fields (WiFi credentials, MAC addresses, and other identifying details) for privacy, so the report is safe to share in support channels. Uploads to tb.thingino.com use HTTPS; if the upload fails, the Web UI reports the error instead of redirecting to an empty page. Recent builds also scrub the MQTT broker address and credentials from the process listing, and the WiFi network name from driver logs and scan results, before the report is written.

Or via SD card: create a `.diag` file on a blank SD card and insert it into the running camera.

## No Image / Wrong Sensor

Thingino detects the image sensor by its ID at boot. If the wrong sensor driver is configured, you see a clear error in the boot log and **no image is produced**. Check the boot log for sensor mismatch messages.

**SC2336P vs SC2337P (Sonoff and similar T23 cameras):** these two dies report the *same* chip ID to the driver, so they cannot be told apart by ID alone -- a profile built for one bound the other's init timings and image tuning, giving a wrong-looking or broken picture instead of a clean error. The sensor driver checks a revision register and selects the right die: a mismatched profile fails loudly at `AddSensor` (the usual "no image" path) instead of silently misbehaving. If your SC2336P/SC2337P camera shows odd colors or a dead image and the boot log mentions a sensor mismatch, identify the exact die and pick the matching profile. Requires a current build.

**T33DL mislabeled as T33LQ:** older SoC identification tables mapped the chip-ID byte 0x11 to "T33LQ", but that die is actually **T33DL** -- so affected cameras reported the wrong SoC name in the Web UI footer and `soc` output, along with several other T32/T33 variant names. Current builds also recognize the T32Pro and CW080 dies. If your camera shows the wrong chip family in the UI, update to a current build; hardware behavior is unchanged.

**Wyze Cam v4 sensor never detected / no video:** on some v4 units the OS04D10 sensor receives its 24 MHz master clock at too weak a GPIO drive strength, the sensor never answers on I2C, and the boot fails with "sensor undetect" -- no image. The camera profile raises the clock pin's drive strength via the device tree, and affected units detect and stream on first boot. If your v4 shows no video with a sensor-probe error in the log, update to a current build.

**SC5336 (T41) broken image after an update:** the SC5336 driver on T41 boards reads the sensor's chip revision as streaming starts; a read taken too early could return the wrong revision and start the sensor with the wrong settings (odd or broken picture). The driver now reads the revision with deterministic timing on every boot. If your SC5336 T41 camera misbehaved after a firmware update, flash a current build.

**T30: stream fails to start (ciao builds):** on T30 boards the video encoder used to be created through a 1-second retry loop; when the first stream channel starts late -- typically after the memory pool has fragmented over a long uptime -- encoder creation could keep failing and the camera produced no stream until a reboot. Current ciao builds create the encoder directly in the channel-creation call, so a late start succeeds. If your T30 camera intermittently shows no stream, update to a current build.

**Streams stop on tiny free memory (RMEM pool too small):** several T31x and T23 camera profiles shipped an RMEM (video memory carveout) size that was too small for Raptor's default buffer pools -- the main stream could lose its second buffer, or pools only fit with motion detection off, showing up as a stream that fails to start or dies erratically (mainly on cameras with small flash/RAM budgets: certain eufy, GNCC, Mercusys MC510, LitoKam M1 and Xiaomi Xiaofang T20L models). Current builds raise RMEM on the affected profiles (for example 23 to 25 MB or 25 to 27 MB) so the pools fit with motion on. If your camera's model is affected, a firmware update fixes it; the symptom on a current build would instead appear as unusually low free memory reported at boot.

**Stalls on low-RAM cameras (7.x kernel):** on small-RAM boards running a 7.x kernel, the kernel's watermark boost raised its free-memory reserve by 4 MB roughly 14 times a second, and the resulting churn eventually evicted the camera's own programs -- the live stream sent only a trickle of frames and snapshots mostly timed out. Current builds set `vm.watermark_boost_factor = 0` and `vm.percpu_pagelist_high_fraction = 200` in the same shipped sysctl drop-in (see [System Config](11-system-config.md#sysctl-drop-ins)) -- the first stops the reserve churn, the second stops each CPU from hoarding several hundred kilobytes of private free pages on a 32 MB camera. If your low-RAM camera streams badly on a 7.x build, update; 3.10 and 4.4 builds are unaffected by this mechanism.

Camera sensors **cannot** be identified visually. Check `/proc/device-info` or boot logs for the sensor model. GalaxyCore sensors (GC-prefixed) generally have better low-light performance.

## Purple / Pink / Tinted Picture

A purple, pink or magenta cast almost always means the IR-cut filter and the ISP colour pipeline disagree: the camera renders with IR illumination while still expecting daylight colours. Three known causes; separate them before changing settings:

1. **Image mode set by hand while the board optics disagree.** The ISP `running_mode` setting only switches the colour pipeline -- the IR-cut filter and IR LEDs are moved by the day/night engine. Forcing the mode directly (script, slider, API call) without the engine leaves the filter out and the lamps on under a "day" pipeline. Let the day/night daemon switch modes, or drive its day/night commands instead of raw ISP settings.

2. **TIMPS restarted (not rebooted) after running a night with day/night disabled.** With `daynight.enabled = 0` the streamer never moves the filter; a restart after dark -- or after a kernel-module swap on a test camera -- leaves the filter out under a day pipeline. A full boot is safe (the boot script inserts the filter), so `ircut on` or a reboot clears it. With day/night enabled, TIMPS drives the filter itself at startup. Reproduced on a T10 in a light box.

3. **Sensor driver misconfigured (mirrored AND mis-coloured).** A picture that is both flipped and tinted is a sensor-driver problem, not a settings problem -- wrong flip/Bayer handling at sensor probe. Update the firmware; if it persists, the camera profile needs a driver fix, not configuration.

4. **Flip configured but the picture starts un-mirrored (T23, TIMPS).** If `image.hflip`/`image.vflip` are set, colours are normal, yet the picture sometimes comes up mirrored anyway after a restart, that was a streamer bug fixed in timps 1.13.3 -- a channel starting about 30 ms later reverted the flip. Requires a current build; afterwards the flip applies on every start.

## WiFi Won't Connect

- Check reason codes in the log (see [Networking](04-networking.md))
- Ensure your WPA2 passphrase is correct
- Try moving the camera closer to the AP
- Verify the WiFi module's GPIO power config in `/etc/thingino.json`
- **SSID / passphrase length limits are in BYTES, not characters**: the SSID must be at most 32 bytes and the passphrase 8--63 bytes. Multi-byte characters (accents, Cyrillic, emoji) count as 2--4 bytes each, so a name that "looks" 20 characters can exceed the 32-byte wall and be rejected -- or silently fail to match anything on SD-card provisioning files. `wlan configure` checks both limits up front and fails with a clear message; if the portal setup or SD provisioning appears to accept the credentials but the camera still won't join, count the bytes. Non-ASCII *characters* themselves are fine -- the parser accepts any bytes as long as the encoding is correct.

**Boards that power WiFi through GPIOs:** some profiles use a `gpio.wlan` pin sequence to power or reset the WiFi module, and that sequence is applied on all kernel builds. If a camera's WiFi was dead from first boot with no driver error and the boot log says "Skipping WLAN GPIO toggling", update to a current build.

**aic8800-based cameras:** the boot script waits for the interface in `ip link` output (not `/proc/net/wireless`, which only lists WEXT-capable drivers -- full-MAC cfg80211 drivers like aic8800 never appear there). If startup shows a "WiFi missing" wait delay even though `wlan0` is up, update to a current build.

**aic8800 cameras dropping off WiFi (periodic blackouts):** builds from 27 November 2026 onward load the driver with power-save and U-APSD disabled (`ps_on=N uapsd_queues=0`), which stops the radio from dozing mid-conversation and getting kicked by the access point. On older builds the pattern is: camera vanishes from the network for minutes at a time, recovers on its own or after a power cycle, with no errors in the camera log. Update to a current build.

**Camera stays disconnected after one network fails to join (multiple saved networks):** with more than one enabled network in the WiFi configuration, an old wpa_supplicant bug could leave the camera offline after a failed join attempt: the automatic retry picked the same access point again and then stopped, never trying the other saved network or starting a fresh scan. Typical symptom: a camera with two or more stored networks goes offline after one bad attempt (for example while an access point was rebooting) and never comes back on its own. Fixed in current builds; update if you hit this pattern.

**First-boot stuck at "Running pre-portal WiFi scan":** during provisioning the camera scans for networks before starting its setup hotspot. A wedged WiFi driver could hang that scan indefinitely -- the camera sits at "Running pre-portal WiFi scan" for ten minutes, never broadcasts the setup AP, and gives no login prompt. Current builds hard-bound the scan to a few seconds. On an older build: power-cycle the camera (a retry usually gets past it), then flash a current build for a permanent fix.

## WebRTC 400 Bad Request (Firefox)

Set `media.gmp-gmpopenh264.enabled` to `true` in Firefox `about:config`.

## WebRTC Audio Drops Out Periodically

If WebRTC audio periodically goes silent for a few seconds while the picture keeps playing, the link is too slow to carry everything: audio is skipped when the connection falls behind instead of queued, so no seconds-old backlog plays later. Improve the link (signal strength, channel congestion) to restore it. The video path degrades more gracefully and hides the same problem.

## No Audio At All on a TIMPS Camera

The vendor audio driver creates the `/dev/dsp` device node before the hardware is actually registered, so on some boards (seen on T30) audio input failed right after a fast boot -- the camera came up completely mute with no error pointing at the cause. The streamer now retries for a second after the node appears, so audio comes up normally (fixed in TIMPS 1.13.5). If a TIMPS camera boots up without audio, update to a current build.

## Settings Won't Save in Web UI

On stable (Prudynt) builds, the Web UI talks directly to the streamer API on port 8080 using an API key at `/etc/thingino-api.key`. If settings fail to load or save:

- Check that the streamer is running: `pidof prudynt_t`
- Verify the API key exists: `cat /etc/thingino-api.key`
- You may need to update to a current build

### Intentionally Rejected Saves

Since the November 2026 hardening, the Web UI rejects some saves on purpose. If a settings page refuses to save, check the value it complained about: malformed IPv4/IPv6 addresses, invalid DNS server entries, invalid booleans and other malformed values are rejected with an error message instead of being written to the config. Enter a valid value and save again; a save that silently succeeded in an older build but produced a broken config now fails loudly instead.

## Unbricking

### Soft Brick (Bootloader Works)

Place `autoupdate-full.bin` on a FAT32 SD card and reboot. This only works when Thingino is already installed. Use a 2GB--8GB SD card for best compatibility.

### Hard Brick (Bootloader Broken)

Use the [universal unbricker](https://unbricker.wltechblog.com/) to create a recovery SD card, then use the flash glitch method (short pins 5 and 6 on the flash chip during power-on).

> **Note:** The universal unbricker does **not** work with Wyze devices.

For flashing with a CH341A programmer, use the [Scriba Web Flasher](https://scriba.thingino.com/) -- it runs in Chrome, no drivers needed.

Unbricker video walkthrough: https://www.youtube.com/watch?v=qDzM3QEmY6Q

## U-Boot NetConsole (No Serial Port Needed)

NetConsole gives you an interactive U-Boot prompt over UDP -- useful on cameras with no serial header (for example Wyze Cam v3) to inspect the boot environment or interrupt a bad boot without opening the case.

> **Availability:** opt-in and currently on the `ciao` branch only (enable `BR2_PACKAGE_THINGINO_UBOOT_NETCONSOLE=y` in the camera defconfig; off by default, byte-identical bootloader otherwise). Not yet on `master`.

On a camera already carrying the shipped defaults, build the client once and reboot the board:

```sh
U=output/ciao/<camera>-<kernel>-<libc>/build/uboot-2013.07
gcc -o $U/tools/ncb $U/tools/ncb.c
$U/tools/netconsole 192.168.1.10 6666   # the board's ipaddr
```

Hold Ctrl-C until the prompt appears; `boot` resumes, `reset` reboots, Ctrl-T exits the client. If keystrokes never arrive, switch to broadcast (`255.255.255.255` instead of the board IP) -- it needs no ARP entry.

**Wired options for WiFi-only cameras:** NetConsole runs over a USB-Ethernet dongle plugged into the USB OTG data port (ASIX AX88772 works out of the box; for an AX88179 run `fw_setenv nc_ethact axg0` on the board). The dongle must be on the same network segment as the client.

**Security:** NetConsole has no authentication. In broadcast mode any host on the subnet can interrupt autoboot and get a U-Boot prompt -- enable it only on trusted networks. To pin a single client: `fw_setenv ncip <your-host-ip>`.

Covers the U-Boot phase only; kernel messages still need a serial console or Linux-side netconsole.

## Reboot Hangs (older builds)

`reboot` can hang forever on older builds: the kernel shutdown path disarms the hardware watchdog, so when shutdown or the low-level restart routine stalls, nothing resets the SoC and the camera sits there until power-cycled. Current builds keep the watchdog armed across shutdown as a fallback -- a wedged reboot self-resets after the configured watchdog timeout. If your camera hangs on `reboot`, power-cycle it and update the firmware.

A second, nastier hang from the same era: rebooting while the flash filesystem is still erasing blocks in the background can leave the boot ROM unable to load U-Boot at all -- the camera then needs a full power cycle before it responds. Current builds stop the flash garbage-collection threads and wait for them to reach a safe point before signalling the reboot, so flash writes have finished before the reset hits. Verified on a Wyze Cam v3, where a reboot right after writing and deleting several megabytes on the overlay used to hang roughly one reboot in five; builds with the fix show zero hangs in twenty. If your camera ever failed to come back after a `reboot -f` following heavy SD/overlay writes, a current build fixes it.

## Copying Files via SCP

Thingino uses Dropbear SSH, which does **not** support SFTP. Always use the `-O` flag with OpenSSH 9.0+:

```sh
scp -O file.txt root@hostname.local:/tmp/
```

Without `-O`, OpenSSH defaults to the SFTP protocol and the transfer will fail.

## curl HTTPS Failures to Some Servers

On-device curl (used by notification scripts such as `send2telegram` and custom webhooks) negotiated TLS 1.3, but the small MIPS TLS stack fails the handshake against some servers -- typically self-hosted endpoints -- with "A field in a message was incorrect or inconsistent". Current builds cap curl at TLS 1.2 across all call sites. If an older build cannot reach your HTTPS endpoint, update the firmware.

The certificate bundle ships refreshed, and a `make update-certs` target lets image builders refresh it from the current Mozilla bundle at build time. If the camera must reach a server whose certificate chain postdates your firmware image, either update the firmware or run `make update-certs` before building.

## Remote Logging to a Syslog Server

The camera can send its logs to a central syslog server (configurable in the Web UI under **Settings**). Two ready-made receiver setups are documented in the firmware docs (`docs/thingino/services/rsyslog.md`):

**Debian/Ubuntu:** install `rsyslog`, enable `imudp` on port 514, restart the service.

**Alpine Linux:** replace the default busybox syslogd with `rsyslog` (`apk add rsyslog logrotate`), keep the shipped OpenRC init script as-is (a custom script that pre-creates the pidfile makes rsyslogd exit silently), and use the `dynafile` parameter for per-camera log files named by source IP -- on rsyslog 8.2604+, `file=` with placeholders is treated literally. Apply changes with `rc-service rsyslog restart` (reload may not take effect).

---

<- [Previous: Firmware Updates](12-firmware-updates.md) | [Next: Glossary](14-glossary.md) ->
