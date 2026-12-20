## Home Assistant

Thingino has native Home Assistant integration via MQTT auto-discovery. No YAML required.

**Setup:**

```sh
jct /etc/thingino.json set ha.enabled true
/etc/init.d/S93ha restart
```

**Available entities:**

| Entity | Type | Description |
|--------|------|-------------|
| Motion detected | Binary sensor | Motion state |
| Motion Guard | Switch | Enable/disable motion |
| IR Cut Filter | Switch | Day/night filter |
| Day/Night Mode | Select | Day/Night toggle |
| Privacy Screen | Switch | Black out video |
| Color Mode | Switch | Color vs monochrome |
| IR LED 850nm | Switch | 850nm IR LEDs |
| IR LED 940nm | Switch | 940nm IR LEDs |
| White Light | Switch | White LEDs |
| WiFi RSSI | Sensor | Signal strength; the camera probes every wireless interface for the reading, so dual-radio boards (for example 2.4/5 GHz combos) report signal instead of staying unknown |
| Brightness | Sensor | Camera brightness, 0--100 percent |
| Day/Night State | Sensor | Current day/night mode (day or night) |
| Snapshot | Button | Take snapshot |
| Firmware Update | Update | Runs the supported full-upgrade path (`sysupgrade -f -B`, with a config backup). Requires the camera to be online with GitHub access |
| PTZ | Buttons | Up/Down/Left/Right/Home |
| Lamp Socket (Wyze) | Switch | On/off control of a Wyze Lamp Socket's switched outlet, alongside the Floodlight v1 light switch |

About the Firmware Update entity: the update-available state comes from the camera's release check. If the check fails (no GitHub access, for example), the entity reports an unknown state only after a check was actually due and produced no result -- earlier builds flipped it to unknown immediately at boot, which made Home Assistant briefly claim an update was available on healthy cameras. If your HA dashboard flagged every camera at startup, update the firmware (stable builds carry the fix).

The Brightness and Day/Night State entities can be enabled or disabled independently of the gain/daynight entities via their own flags; Brightness is only discovered on cameras running the daynightd daemon.

On Raptor builds the agent adapter reads exposure and gain from Raptor's `rvd` runtime interface, and gain is reported in **dB** with a brightness entity that does not depend on daynightd. On builds that predate these changes the gain entity stays unknown.

Settings are validated: invalid values sent to the configuration pages (for example a malformed boolean) are rejected instead of being written to `/etc/thingino.json`.

Disable individual entities:

```sh
jct /etc/thingino.json set ha.enable_reboot false
```

All MQTT topics use the prefix `cameras/<hostname>/`. The camera's **hostname** is its identity, making it easy to identify cameras in your HA dashboard.

Discovery topics use a sanitized node id derived from the hostname: HA silently drops discovery topics whose node id contains characters outside `a-zA-Z0-9_-`, so an FQDN-style hostname like `cam-hall.rdw.one` is sanitized for discovery only -- state topics still use the full hostname -- and such cameras appear correctly in HA.

The HA integration also auto-discovers the camera's **sensor model** and **device model** from `/etc/os-release`, so the correct hardware name appears in HA automatically.

## Programmable buttons

Cameras and doorbells with a physical button expose it as a Linux input key. The `thingino-button` service watches the button and runs shell commands from `/etc/thingino-button.conf` when it is pressed, released, or held.

Rules are one per line:

```
KEY_<name> <action> <seconds> <command>
```

- **Key names:** `KEY_0` through `KEY_9`, `KEY_MINUS`, and `KEY_ENTER`. Doorbell products map the doorbell button to `KEY_1`; the setup button on most cameras is `KEY_ENTER`.
- **Actions:**
  - `PRESS 0` -- command runs the moment the button goes down.
  - `RELEASE 0` -- command runs when the button comes back up.
  - `TIMED <seconds>` -- command runs on release if the button was held at least that long. When several TIMED rules match a hold, only the one with the longest time runs.
  - `TIMED_FIRE <seconds>` -- command runs while the button is still held, as soon as the time elapses.
- **Command:** the rest of the line, run through `/bin/sh`.

On Wyze doorbells, `KEY_1` ships configured to ring the chime (`doorbell_event button_press`) and play a local doorbell sound. Rules you append run alongside those.

On master builds the doorbell button has a single owner, the `thingino-doorbell` package: it provides the press handling, the indicator LED blink, the Home Assistant `doorbell` sensor event and the local doorbell sound, and chime integrations (like the Wyze wireless chime) plug in as hooks of that package instead of shipping their own copy of the button script. The Wyze Video Doorbell v2 no longer installs the v1's wireless chime package -- its stock firmware only rings a wired chime, and nothing in the v2 talks to the CC1310 radio.

### Example: webhook on doorbell press

```sh
echo KEY_1 RELEASE 0 send2webhook -u http://192.168.1.10:9000/hooks/chime -m \'{"action":"chime"}\' >> /etc/thingino-button.conf
/etc/init.d/S15thingino-button restart
```

Notes:

- `PRESS` and `RELEASE` differ only by the physical press duration (typically 0.1--0.3 seconds). Either is fine on a doorbell button.
- On setup buttons, prefer `TIMED` rules for user commands: `PRESS` and `RELEASE` fire on every press, including the long-press maintenance holds (a 5 second hold resets wireless, a 20 second hold factory-resets the camera), while a `TIMED` rule below those thresholds stays silent whenever a longer hold action claims the event. When two TIMED rules share the same duration, the one listed first in the file wins.
- Keep each rule on its own line, and add it once -- re-running the `echo` line duplicates the rule and the command fires twice per press.
- The file lives on the writable overlay: rules survive reboots but a firmware reflash resets them.

### Seeing button events

```sh
logread | grep thingino-button
```

Each press logs the detected key code and which rule fired.

## MQTT

Thingino includes `mosquitto_pub` and `mosquitto_sub` clients. Configure broker settings under **Services -> MQTT Subscriptions** in the Web UI.

Motion publish script: `/usr/sbin/send2mqtt`

**Encrypted brokers (MQTTS, port 8883):** TLS uses the OS certificate store (`--tls-use-os-certs`), so brokers with valid certificates -- a Let's Encrypt-secured Home Assistant broker, for example -- connect without extra setup.

If your MQTT broker drops and comes back (a Home Assistant restart, for example), the camera re-asserts its availability automatically -- entities come back on their own instead of staying unavailable until the next discovery cycle (an hour by default) or a reboot. The re-assert cadence is tunable: set `availability_interval` (default 60 seconds, minimum 60) in the Web UI's HA timing section or with `jct` -- the check runs once per state poll, so the effective cadence lands on a multiple of `state_interval` (roughly every 60-90 seconds with the defaults).

When the integration is stopped (or the camera shuts down), it now publishes a clean `offline` status before exiting: any stray discovery or state publishers are reaped first, the offline is sent reliably (QoS 1, matching the retained will), and `online` is never re-asserted after the stop begins. A short window where the broker is unreachable can still leave a stale retained message behind; after an outage, restarting the integration or waiting for the next periodic state publish clears it.

## Matter (rmtd)

Recent master builds can expose the camera to Matter controllers (Home Assistant, Apple Home, Google Home) via the `thingino-matter` package (daemon `rmtd`). It adds a WebRTC live view with Opus audio, snapshots, and motion zones to your Matter hub, in roughly 0.4 MB.

The package is off by default (`BR2_PACKAGE_THINGINO_MATTER=n`), and even when installed the service stays off until you switch it on in **Services > Matter**, or with `rmtd-setup enable` from the shell. When enabled, the camera appears to controllers as a Matter camera device; enable it only on one hub at a time as with any Matter device.

## Apple HomeKit (rhkd)

Current builds include an optional native HomeKit camera daemon (`thingino-rhkd`, selected via the package menu when the raptor streamer is in use). With it enabled, the camera is added to Apple's Home app directly -- no Homebridge, no HAP-NodeJS, no bridge device:

- **Live view**: H.264 video and Opus audio stream straight from raptor's rings over SRTP.
- **Two-way audio**: the controller's audio plays through the camera speaker.
- **Snapshots** and **HomeKit Secure Video** recording (fragmented MP4 with AAC-LC audio) via the HomeKit Data Stream.
- **Camera settings in Home**: on/off, night vision, status light.
- **One motion sensor per detection class** (rhkd 0.10+): each class the streamer detects (person, vehicle, and so on) appears as its own motion sensor in Home, so automations can trigger on *what* moved rather than just *that* something moved. Sensors are named after their detection model.
- A **Services > HomeKit page** in the web UI shows the setup code and QR code.

Motion-triggered recording is fed by raptor's built-in motion detection (the default "move" IVS algorithm). For the Home app to show the motion sensor -- and for Secure Video to record on motion -- motion must be switched on in `/etc/raptor.conf` (`[motion] enabled = true`). The package leaves it off by default, because that switch also controls raptor's own recording.

The daemon requires the raptor stack (RVD video/JPEG rings, RAD audio ring, Opus support) and pulls in the FAAC encoder automatically.

## NVR / VMS Compatibility

Thingino works with most NVR/VMS software via ONVIF or direct RTSP:

| Software | Method |
|----------|--------|
| UniFi Protect | ONVIF |
| Frigate | ONVIF (see note) |
| Blue Iris | ONVIF |
| Synology Surveillance Station | ONVIF (see note) |
| iSpy / Agent DVR | ONVIF |

Note for Synology Surveillance Station: cameras can opt into compatibility shims that coax Synology's non-standard camera setup flow (synthetic CreateProfile response, deletable SynoProfileToken). On custom builds enable the `Synology Surveillance Station compatibility` package option (build-time) and set `"adv_synology_nvr": true` in `/etc/onvif.json` at runtime. Default builds stay strictly ONVIF spec-compliant.

Note for Frigate + PTZ cameras: Frigate reads the camera's PTZ preset **names** from `GetPresets`, so the descriptions you set in the web UI appear in Frigate's preset menu instead of generic `preset_N` labels. Frigate keys its menu by the lowercased name and the preset token is unchanged, so existing `GotoPreset` calls keep working.

Note on picky ONVIF controllers: since late November 2026, thingino's ONVIF service accepts SOAP request bodies that begin with whitespace (for example a newline before the XML envelope). A few NVR and home-automation clients emit exactly that; on older builds their discovery or control requests were rejected outright. If ONVIF discovery silently failed for one specific controller before, update the firmware and try again.

New in December 2026, the ONVIF service also exposes **Recording Search (ONVIF Profile G)**: NVRs that support it (Synology Surveillance Station, for example) can browse and search the camera's own SD-card recordings — timeline, playback, and recorded-video download — through ONVIF alone. The same release adds HTTP digest authentication for event subscriptions: credentials are now required to subscribe, an HTTPS callback address is refused at Subscribe time instead of failing later, ended subscriptions no longer get their IDs reused, and PullMessages only answers for live subscriptions.

---

<- [Previous: Motion Detection and Alerts](08-motion-alerts.md) | [Next: PTZ (Pan-Tilt-Zoom)](10-ptz.md) ->
