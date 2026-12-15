## Motion Guard

Motion detection uses the SoC's hardware IVS (Intelligent Video System). Enable it from the Web UI under **Motion Guard**.

Motion is configured in `/etc/prudynt.json` under the `motion` section. Key settings:

- **Sensitivity** -- Motion detection sensitivity level
- **ROI (Region of Interest)** -- Define rectangular regions to monitor for motion
- **Cooldown time** -- Seconds to wait before allowing another motion trigger
- **Video length** -- Duration of recorded clips when motion is detected
- **Monitor stream** -- Which stream to monitor (0 = main, 1 = sub)

ROI coordinates are interpreted against the monitored stream's own resolution, not the sensor's, so an ROI drawn for the substream matches the frames the motion engine actually sees. If an ROI on an older build seems offset, re-save it after updating.

Alert timing differs by alert type: speaker alerts and text-only notifications fire the moment motion is detected, while snapshot/clip uploads wait for the recording to finish (up to `video_length` + 10 s). On builds before this change, speaker alerts lag noticeably behind the event on long clip settings.

## Alert Methods

When motion is detected, Thingino can send alerts via:

| Method | Script | Description |
|--------|--------|-------------|
| MQTT | `send2mqtt` | Publish a message to your MQTT broker |
| Email | `send2email` | Send notification email |
| Telegram | `send2telegram` | Send message via Telegram bot |
| Webhook | `send2webhook` | HTTP callback to a custom endpoint |
| ntfy | `send2ntfy` | Push notifications via ntfy.sh |
| Gotify | `send2gotify` | Self-hosted push notifications |
| Pushover | `send2pushover` | Push notifications to iOS/Android/desktop |
| FTP | `send2ftp` | Upload snapshots/clips to an FTP server |
| FTPS | `send2ftp` | Same upload over explicit TLS (AUTH TLS, port 21) for hosts that require it, e.g. Hetzner Storage Box -- enable "Use FTPS (explicit TLS)" in the notification settings; self-signed certificates are supported via the ignore-certificate option. The scheme is curl's explicit-TLS variant, not implicit TLS on port 990 |
| Storage | `send2storage` | Save recordings to SD card or NFS |
| XMPP | `send2xmpp` | Send message via Jabber/XMPP |
| Speaker | `playonspeaker` | Play an audio alert through the camera's speaker |

Enable via the Web UI under **Tools** or through `jct /etc/prudynt.json`.

**Note on master builds**: `send2xmpp` is a master-branch addition; on ciao/stable only the methods listed above it are available.

The XMPP and ntfy tool pages now load the standard navigation and footer (fixed November 2026); on older builds these pages could appear without the menu bar.

`send2ntfy` honors the configured scheme/SSL, sends the title and priority headers correctly, and forces HTTP/1.1 (HTTP/2 uploads to ntfy.sh stall around 84%). `send2webhook` sends a raw JSON POST body for text-only messages and a proper multipart payload when a photo/video/file is attached.

**Motion sensitivity applies to the whole frame:** when OSD burn-in splits the motion grid into horizontal strips around the timestamp, every strip honours the configured sensitivity, the timestamp exclusion zone is measured from the actually rendered timestamp, and changing the sensitivity applies without a manual restart.

**Motion snapshots are always fresh:** the snapshot attached to a motion alert is captured for that event, even with the snapshot worker idle (`jpeg_idle_fps=0`), instead of delivering the stale frame left in the snapshot buffer.

**Snapshots and clips land with readable permissions:** storage uploads (SD card or NFS, including the test snapshot) are written mode 644, so whatever lands in your share is readable by your NVR, HA, or other local users. On older builds the workaround was `find /mnt/... -name '*.jpg' -perm 600 -exec chmod a+r {} +`.

**Motion events are suppressed while pan/tilt motors are active:** the motors daemon publishes `/run/motors-active` while a move is in flight, and every streamer's motion bridge (Prudynt, Raptor, TIMPS) checks it, so panning the camera does not fire false motion alerts or clips.

**Notification attachments now carry real file names (ntfy):** motion snapshots sent via ntfy arrive named `photo-20261117-184212.jpg` (and clips as `.mp4`) instead of a raw temporary name like `send2_photo.hrzSDt`, which made iOS save them as a generic "data" file. Your ntfy tool needs no change. Related fixes: notification targets with special characters work reliably -- destination paths, captions, filenames, and credentials containing spaces or shell metacharacters are passed to the upload tools verbatim. Other related behavior fixes: FTP uploads continue past a failed file and the script exits nonzero if anything failed (so your pipeline can detect partial uploads), ntfy picks the right scheme for `https://` targets and titles attachments with their file name, storage recordings land in paths relative to the configured template with readable permissions even when the write fails partway, and Telegram captions are JSON-escaped and file uploads use the document endpoint.

## send2 Toolkit Architecture (master)

On the master branch the send2 notification scripts live in a standalone `thingino-send2` package shared by all three streamers (Prudynt, Raptor, TIMPS), with per-streamer adapter helpers:

- Capture is split per streamer -- no runtime streamer branching, each streamer uses its own adapter (`prudynt-helpers` for Prudynt, snapshot helpers for Raptor/TIMPS)
- Storage and FTP extensions handle extensionless temporary files correctly
- Raptor ships a live motion->send2 bridge (`raptor-motion` + `S32raptor-motion`), so motion alerts work with Raptor, not just Prudynt
- Settings live in `/etc/send2.json` as before

**Storage path names:** the storage target's device path supports a `%hostname` token, and it now expands at run time even when the config was written by hand or restored from an older image (the Web UI always expanded it on save). Earlier builds created a literal `%hostname` directory under the mount instead of a per-camera folder. If your NFS/SD storage root contains a folder literally named `%hostname`, rename it to the camera's hostname and update the firmware (stable builds carry the fix).

**Motion clips coexist with the continuous recorder (ciao):** with the SD-card recorder armed, motion-triggered clips no longer collide with it. An event landing while a recorder segment is in flight is skipped cleanly instead of producing an empty or failed clip, stale recorder flags are cleared instead of silently blocking later clips, and when the storage mount (SD card or NFS) is the only enabled consumer, motion clips are recorded straight to it. On older builds, arming the continuous recorder could break motion clips until a reboot.

## Audio Alerts (Speaker)

Cameras with a built-in speaker can play audio alerts when motion is detected. Configure this from the Web UI under **Motion Guard**:

- **Speaker file** -- Optional. Audio file to play (must be Opus format on 8 MB flash cameras; MP3 requires 16 MB+ flash). Leave it empty to use a bundled sound: the test button plays `chime_1`, motion alerts play `motiondetectionactivated`.
- **Volume** -- Speaker volume (0--120)
- **Gain** -- Audio gain (0--31)
- **Repeat** -- Number of times to play (0 = forever)

The speaker settings share a save button with motion detection settings. Use the **Test** button to preview the sound without triggering motion; when no speaker file is configured it falls back to the bundled sound and reports the real result. On recent builds the test plays exactly the file typed in the **Audio file path** field; earlier builds always played the bundled `chime_1` regardless of what the field held (stable builds carry the fix).

### Night-Only White Light on Motion

Distinct from the speaker alert: on cameras with white-light LEDs, a motion event at night can trigger a brief white-light flash (colour view, up to two minutes, then back to IR) without changing the camera's day/night mode. This is configured on the Day/Night page, not under Motion Guard -- see [Night Vision](07-night-vision.md#motion-triggered-night-white-light).

---

<- [Previous: Night Vision and Lighting](07-night-vision.md) | [Next: Home Automation and Integration](09-home-automation.md) ->
