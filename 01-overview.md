## What is Thingino?

Thingino is open source firmware that replaces the stock firmware on IP cameras powered by Ingenic T-series SoCs (T10, T20, T21, T23, T30, T31, T32, T33, T40, T41). You get a full-featured camera system with RTSP streaming, ONVIF support, motion detection, night vision, and home automation integration -- without cloud dependencies or vendor lock-in.

## Design Philosophy

- **Tailored, not universal** -- Each camera gets firmware built specifically for its hardware, with minimum overhead.
- **Common sense engineering** -- Simplicity and practicality over unnecessary complexity.
- **Open source** -- All components, including U-Boot and the Linux kernel, are publicly available.

## Streamer

Thingino's stable release builds use **Prudynt**, the production streamer. OSD data is embedded as SEI metadata in the H.264 stream by default; ciao builds offer an optional burn-in mode that renders OSD directly into video pixels.

**TIMPS** (Tiny IMP Streamer) is a lightweight alternative by Lu-Fi, available as an optional package. It offers on-demand encoding (idle at 0% CPU), a live control API (POST/GET /control), SSE event push (/events), per-stream TrueType OSD, grid motion detection (IMP_IVS), native day/night detection, privacy cover masks, local SD recording, and optional Opus audio codec. It supports RTSP Digest/HTTP Basic auth and token auth. On low-RAM boards recent builds ship with the **substream disabled** (`video1.enabled = 0` in `/etc/timps.conf`): only the main stream exists, ONVIF advertises no ch1, and the WebUI control bar shows a single stream. Set `video1.enabled = 1` and restart timps to bring the substream back.

**Divinus** is a third, experimental streamer option: a compact proof-of-concept for T31 cameras with RTSP, a snapshot web server and fMP4 recording. Select it at build time, run it by hand and tune `/etc/divinus.yaml`; it is not yet wired into the WebUI, day/night or ONVIF the way the other two are (see [Streaming](05-streaming.md)).

**Raptor** is the next-generation modular streaming system, currently in development builds only. It will become the default in future releases. Raptor uses **daynightd** as its day/night engine (the successor to the older RIC tool), with dedicated `daynight`, `ircut`, and `light` wrapper scripts for both Web UI and command-line use.

The **open-isp** package is also integrated in master and ciao builds -- a complete open media stack for ISP tuning and development, including an `isp-inspector` tool that displays exposure values as log2 stops.

## SoC Support

Thingino runs on **Ingenic** T-series SoCs (T10, T20, T21, T23, T30, T31, T32, T33, T40, T41). The first T32 camera profile is the Cinnado D1 T32LQ; experimental builds now also exist for T33 boards (November 2026, OpenIMP-based). Treat both as test-quality. Board, SoC and kernel support for **SigmaStar** is fully merged (Infinity6e/SSC30KQ first; the Infinity6C family and its device trees completed December 2026), but there are no SigmaStar camera profiles yet, so no usable SigmaStar camera builds exist. New profiles continue to land: the TP-Link Tapo C200 gained a T31L variant and the Noorio T110 (T41NQ) and Noorio T120 (T41NQ, 8MP GC8613 sensor, USB Wi-Fi) joined in November 2026. The Noorio T110 has since been promoted out of experimental status into the standard release builds, and the Tapo C210 profile now drives its motor GPIOs high at boot so the motors behave correctly from power-on instead of only after the motor service initializes. The TP-Link C210's Wi-Fi module now gets a brief boot-hold during startup, which stops the 2.4 GHz radio from dropping until the driver loads -- if your C210 previously showed up without Wi-Fi after a power cycle, current builds fix that.

## Kernel lines

Newer master builds carry two kernel lines side by side. Vendor kernels (3.10.14 / 4.4.94) remain the default for existing profiles; the **mainline 7.4** line replaced the experimental 7.1-rc1 in late November 2026 and is opt-in per profile -- the Vanhua Z55 (T31X) is the first camera shipping on it. The 7.4 roster has grown quickly since: the Cinnado D1 T32LQ now has a mainline variant alongside its vendor-kernel profile, the T10L (JXH42) and Wyze Cam v2 gained 7.4 profiles, and T32/T33 mainline enablement landed (still test-quality). Newly added 7.4 profiles include the Jooan W8-U (both sensor variants), the Wyze Cam v3 Pro (NOR), the Vanhua Z66SI (T41NQ), and a green T10 with OV9712; the T41 family has now joined the 7.4 roster, and December 2026 added the Galayou Y4 (T23N) and Wansview W7 (T31L) alongside a Wyze Pan v2 7.4 profile and a Vanhua S62i (T40XP, wired Ethernet); mid-December added the Wyze Cam v4 (T41NQ, OS04D10) as an experimental 7.4 variant next to its vendor-kernel profiles, and the Aobocam A12 (T23DL, JXH63P sensor, TXW901U Wi-Fi) joined as an experimental 7.4 V4L2 profile — its 32 MB of RAM carry a single 1280x720 stream with the OSD -- the newest additions start in the experimental group and graduate after hardware validation. 7.4 boards get **zram swap** (lzo-rle) enabled by default, which adds usable RAM headroom on small-memory cameras. On the 7.4 line the OmniVision **OS02N10** sensor now has a proper mainline driver, and the sensor framework gained a dual-sensor shim that can bind a frame-synchronised sensor pair on the T23 (both sensors on V4L2 drivers, each keeping its own image tuning). If your build is on a vendor kernel, none of this applies to you; check your kernel with `uname -r`.

See [thingino.com](https://thingino.com) for the full list of supported cameras.

## SNMP Monitoring

Thingino includes an optional **thingino-snmpd** package (mini-snmpd 2.0) for network monitoring via SNMP. When enabled, it integrates with the Web UI as a plugin and exposes camera system metrics to SNMP managers like PRTG, Zabbix, or LibreNMS.

## Unsupported Camera Types

**Solar and battery-powered cameras are not supported.** They use the Zeratul platform with a separate MCU that controls power -- Thingino cannot keep the main SoC powered on.

## Secure Boot (eFuse-Locked) Cameras

Some cameras ship with eFuse secure boot locked: Wyze Cam V4, Wyze Doorbell V2, Wyze Cam Pan 3/4, and select Galayou, Xiaomi, and Camsoy models. Thingino `master` builds patch the U-Boot SPL at build time (the `secureboop` package) so firmware images boot on these SoCs. Models on T23/T32/T40/T41 need no extra data; T31-based locked models additionally require the vendor RSA modulus extracted from a stock flash dump.

Note: the Wyze Cam Pan v3 profiles spent several weeks in the experimental camera group while the port was being finished. As of mid-December 2026 they are hardware-validated and **promoted back to the stable camera group** (#2555): SD-card install works, pan/tilt calibration runs correctly out of the box, and standard stable images are served again.

New stable profiles keep landing as well: the Okam QC5 (T23N, OmniVision OS02N10 sensor, AIC8800U WiFi) joined the stable camera group on master builds in December 2026, with experimental variants for the kernel 7.4 line and dual-sensor setups.

## Community

- **Telegram**: https://t.me/thingino
- **Discord**: https://discord.gg/gFc9jR2eXV
- **Wiki**: https://github.com/themactep/thingino-firmware/wiki

## Video Guides, Unbricking & Installer Images

- **[WLTechBlog on YouTube](https://www.youtube.com/@WLTechBlog)** -- Step-by-step installation and unbricking videos, plus a curated list of cameras that are easy to install Thingino on.
- **[Universal Unbricker](https://unbricker.wltechblog.com/)** -- Web tool by Josh at WLTechBlog that builds a per-camera unbrick image for the flash glitch recovery method. Check the device list for supported models.
- **[thingino-installers](https://github.com/wltechblog/thingino-installers)** -- Ready-made per-model SD-card installer images for the first flash from stock to Thingino. Installers are for initial installation only -- never use them to update an existing install; do a full firmware upgrade afterwards instead.

## Web Tools

Two browser-based tools make Thingino more accessible:

- **[Image Builder](https://image-builder.thingino.com/)** -- Select your branch and camera model, and it builds a fresh firmware image in about 18 minutes. Useful if you cannot do a local build.
- **[Scriba Web Flasher](https://scriba.thingino.com/)** -- A browser-based CH341A flash tool (read, write, erase) that runs in Chrome. No drivers or local software to install. This is the recommended method for flashing with a programmer.

---

[Next: First Boot & Initial Setup](02-first-boot.md) ->
