## sysupgrade (OTA)

If your camera has internet access, the fastest way to update is `sysupgrade`. It downloads and flashes a full firmware image directly from GitHub.

**Full upgrade from GitHub:**

```sh
sysupgrade -f
```

> **Warning:** `sysupgrade -f` performs a **full flash** -- it overwrites the data partition and **resets the U-Boot environment** (WiFi credentials, root password). You will need to reconfigure the camera after upgrading.

**Flashing a local file:**

```sh
sysupgrade /mnt/mmcblk0p1/autoupdate-full.bin
```

`sysupgrade -f` also accepts a **local file** as its argument -- handy when the camera has no GitHub access but you can stage the image on its SD card: `sysupgrade -f /mnt/mmcblk0p1/thingino-<profile>.bin` stages the file locally and flashes it as a full upgrade (with config backup if you pass `-B`). A URL after `-f` is rejected -- the full-upgrade path only downloads from GitHub when run without a file; use a bare `sysupgrade <URL>` for a direct URL flash.

**Flashing from a URL:**

```sh
sysupgrade http://example.com/firmware.bin
```

**Which branch you get:** `sysupgrade -f` pulls from the branch your camera's build tracks. A ciao (stable) camera pulls ciao firmware and stays on stable. Master-branch builds publish to their own dated release tags (`master-YYYY-MM-DD`) instead of the generic `latest` tag, so a master camera pulls master firmware and stable cameras are never served a master build.

**Switching branches:** `sysupgrade -f -t BRANCH` upgrades into the branch you name (`sysupgrade -f -t ciao` moves a master camera to stable, `-t master` moves a stable camera to the master nightlies). This rewrites the branch the camera tracks, so every later `sysupgrade -f` pulls from the new branch until you switch again.

sysupgrade supports selective partition flashing and config backup/restore alongside full upgrades; a full upgrade still resets the environment.

**Reliability behavior:** during flashing, sysupgrade takes over the hardware watchdog (instead of just disarming it) to ensure the camera reboots cleanly even if flashing stalls, and keeps `dd` output quiet for cleaner logs. The reboot sequence after flashing runs from a tmpfs copy of busybox, so the flash and reboot do not depend on a rootfs being unmounted underneath them.

**Sensor mismatch protection:** before flashing anything, sysupgrade compares the image's target sensor against the sensor actually detected on the camera and refuses the upgrade on a mismatch. This protects against flashing, say, an SC2336 image onto an SC2337P camera -- the flash would brick the video pipeline and force a rescue over SD card or serial.

**Partition layout:** the flash loop writes each running MTD device the image bytes at the same absolute offsets (32K blocks, with a byte-addressing fallback), so the image is copied byte-for-byte regardless of how the image itself is partitioned. The virtual `upgrade` partition is skipped, since it overlaps kernel/rootfs/extras. When upgrading, sysupgrade copies the partition layout from `/proc/cmdline` into the U-Boot environment if the environment has no `mtdparts` variable (for example after an env reset or a full-chip flash), and `flash-ota` (`make ota-upgrade`) falls back to reading the layout from `/proc/cmdline` -- what the running system actually booted with. If an older build aborts with "ERROR: cannot read current mtdparts", update to a current build or seed the variable manually (`fw_setenv mtdparts '<layout from /proc/cmdline, without the mtdparts= prefix>'`) and re-run.

**Oversize guard:** a flash is rejected *before* erasing anything if the image is bigger than the sum of the camera's real partitions, and `make ota` runs the same preflight checks at build time (kernel, data, bootloader slot, and total image size against the layout). An oversized build fails cleanly instead of leaving the camera with a zero-byte data partition. Nothing to configure; if you ever see the refusal, your build config overflows the camera's flash chip.

**Rootfs-only flashing:** `sysupgrade -r` flashes only the rootfs partition and requires a current build -- older builds could compute a zero rootfs size and erase the rootfs before aborting, leaving the camera unbootable. A full image (`sysupgrade -f` or a full `.bin`) does not run this code path. Note `make ota-rootfs` flashes without a config backup, so settings reset; prefer `make ota-upgrade IP=<camera>` for rootfs+data flashing from your build host.

**RAM:** a full-image OTA needs only the firmware size plus about 2 MB of headroom in free `/tmp` (RAM), so it works on low-RAM cameras (64 MB and less) with a storage card mounted.

**Staging cleanup:** older builds deleted parts of the writable overlay to "free space" before every OTA upload -- on current kernels this could corrupt directory listings of the running system until the next reboot, and the upload then failed with `scp: /sbin/sysupgrade-stage2: No such file or directory`. Current builds leave the overlay alone and check up front that the staging path is writable, reporting that condition plainly instead of failing mid-upload. If an older camera fails an OTA exactly that way, reboot it once (clears the wedged state) and update.

**SD-staged uploads** (build-host OTA that stages the image on the camera's storage card) are hardened too: the pre-flight check now writes and reads back a real test block -- catching a card that has silently gone read-only before the multi-megabyte upload even starts -- and a failed SD upload is retried once through internal storage. A stale half-written image left on the card by a previous failed attempt is removed before probing. Nothing to configure; if you ever saw an OTA die partway with a full SD card, a current build handles it.

**Config backup:** full upgrades snapshot your selected config files to the backup partition *before* flashing and skip that partition during the full-chip flash, so the snapshot survives; the payload is compressed with gzip when available. Boards without a `backup` partition are told so plainly -- the upgrade prints "no backup partition on this board, config is not saved" and continues instead of announcing a backup it cannot write, and a manual `cfg-backup write` reports the missing partition the same way. Run `cfg-backup restore` after the reboot to put the files back, or let the automatic restore handle it: a one-time `S37cfg-autorestore` init script runs at first boot after an upgrade, restores your files if a valid backup snapshot is present, and reboots once into the restored config. On a fresh install (no backup) it quietly removes itself; if the restore fails, it stays and retries on the next boot. The restore runs before the network comes up, but that is fine -- it only touches local files, no network needed. (A factory reset wipes the backup tarball too, so a reset is a clean start -- see [First Boot](02-first-boot.md#factory-reset).)

The default backup list includes `/etc/thingino.json`, TIMPS streamer settings (`/etc/timps.conf`), and ONVIF settings (`/etc/onvif.json`); current master builds also add your Wi-Fi credentials (`/etc/wpa_supplicant.conf`) and the ONVIF profiles archive (`/etc/onvif.archive.tar.gz`). The backup list is the same on master and ciao, and on ciao the camera **name and raptor.conf** (`/etc/raptor.conf`) are preserved across a full upgrade alongside the rest. See `/etc/cfg-backup.list` for the full list and the "You can add more paths" section at the bottom for adding your own.

**PTZ commands after an upgrade (master):** the ONVIF settings archive carries the camera's PTZ command lines, which means an older copy could override the command set a new firmware expects -- the visible symptom would be a PTZ controller that moves the camera wrongly (or not at all) after the upgrade. Current master builds re-take the PTZ command keys from the firmware's own template at discovery start, so PTZ keeps working across upgrades; other ONVIF settings you changed are still restored from the backup untouched. If PTZ misbehaves after upgrading an older build, update to a current one.

**Config file location:** the camera's config lives at `/etc/thingino.json`. If a script on your build references `/dev/thingino.json`, update to a current build -- configs in `/dev` did not survive a reboot.

## SD Card Update

The most reliable update method, especially for cameras with unreliable WiFi:

1. Download the firmware `.bin` for your camera from [thingino.com](https://thingino.com) or build it with the [Image Builder](https://image-builder.thingino.com/)
2. Copy it to a FAT32 SD card (MBR partition table) as `autoupdate-full.bin`
3. Insert the SD card and reboot the camera
4. The camera flashes automatically on boot

> **Important:** The `autoupdate-full.bin` method only works when **Thingino is already installed** -- it is processed by Thingino's U-Boot. It will not work on factory/stock firmware.

> **SD card tip:** Use a 2GB--8GB card. Some 16GB and 32GB cards may not be recognized in U-Boot's 1-bit MMC mode, particularly on T23N cameras.

## Web UI OTA

The Web UI upgrade page (tool-upgrade) is **not available** in standard production builds. It only appears when developer packages are enabled at build time (`BR2_THINGINO_DEV_PACKAGES=y`). For normal users, use `sysupgrade` or the SD card method.

## Checking Your Current Version

```sh
cat /etc/os-release
```

## Can't Find OTA in the Web UI?

OTA is not in the Tools menu for production builds. If you need to upgrade and do not have SSH access, use the SD card method above.

---

<- [Previous: System Configuration](11-system-config.md) | [Next: Troubleshooting](13-troubleshooting.md) ->
