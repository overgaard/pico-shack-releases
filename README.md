# Pico-Shack

Pico-Shack is a ham-radio shack display for the **Raspberry Pi Pico 2 W** with a
**Pico DVI Sock** (RP2350 HSTX) HDMI add-on board. It shows world clocks, a flat
world map and 3D globe with grayline day/night shading, satellite tracking,
weather, Space Weather, band conditions, HF path, DX spots and aurora; outputs
HDMI video/audio (including Morse code and WAV samples); serves VNC and a web
configuration/remote-control page over Wi-Fi; and supports plain MQTT
notifications and satellite publishing on the local network.

This repository contains **binary releases only**. Source code is not published
here at this time.

---

## IMPORTANT: Wi-Fi range and the HDMI board

Due to the construction of the Raspberry Pi Pico 2 W and the HDMI board, **the
HDMI signal interferes with the Pico 2 W's Wi-Fi antenna**. The device needs to
be **very close to the Wi-Fi access point** to get a reliable connection,
especially in the higher video modes.

**A hardware/software solution is being worked on.** Until then:

- Place the Pico very close to the access point (ideally the same room).
- If the device cannot associate at boot, try a lower display mode (for example
  640x480 or 800x600) and power-cycle it.
- If Wi-Fi is unavailable, the device automatically starts the setup access
  point **`pico-shack-setup`** so it can still be configured locally.

---

## Download and flash

Current release: **v0.1.2**

| File | Description |
|---|---|
| [pico-shack-0.1.2.uf2](pico-shack-0.1.2.uf2) | Firmware image for Raspberry Pi Pico 2 W |
| [SHA256SUMS.txt](SHA256SUMS.txt) | SHA-256 checksum |
| [RELEASE.txt](RELEASE.txt) | Release/build notes |

v0.1.2 adds the insistent satellite in-range alert (off / once / insistent in the web UI: 3 chimes, then every 15 s for the first minute while in range) and reduces Aurora view redraws to every 60 s. It includes the v0.1.1 low-heap crash/hang fixes for the 3D globe, Aurora and Space Weather views and the build toolchain notes.

Verify the download (Linux/macOS):

```sh
sha256sum -c SHA256SUMS.txt
# macOS: shasum -a 256 -c SHA256SUMS.txt
```

### Flash the Pico

1. Disconnect the Pico 2 W.
2. Hold the **BOOTSEL** button while connecting it to USB. It mounts as a drive
   named **RP2350**.
3. Drag **`pico-shack-0.1.2.uf2`** onto the **RP2350** drive.
4. The Pico reboots automatically into Pico-Shack.

No programmer or Arduino installation is required. Flashing the firmware does
not erase the device's LittleFS settings/audio files if it was already
configured; a brand-new/blank Pico gets its filesystem created on first boot.

---

## First boot and Wi-Fi setup

A release binary contains **no Wi-Fi credentials, callsign or location**. On
first boot you will see the PICO-SHACK splash screen and, with no usable Wi-Fi
configured, the device starts the setup access point:

1. Connect a phone/PC to Wi-Fi network **`pico-shack-setup`**.
2. Open **<http://192.168.4.1/>**.
3. Enter your Wi-Fi SSID/password, callsign, QTH latitude/longitude, timezone
   and any optional settings, then press **Save**.
4. The device reboots to apply Wi-Fi settings and joins your network.
5. Open `http://<pico-ip>/` (shown on the splash/panel) for configuration, or
   `http://<pico-ip>/remote` for the remote-control page.

On a normal boot the splash stays up until Wi-Fi connects. The device has no
authentication on HTTP/VNC; use it only on a trusted LAN.

---

## Features

- **Views:** flat world map, 3D globe, aurora globe, sky scope, pass-plan
  elevation profiles, Space Weather, band conditions, HF path/LUF-MUF/FOT, DX
  spots, weather overlay, special slideshow cycling.
- **Maps:** coastlines, day/night shading (grayline), QTH marker, Sun/Moon,
  satellite footprints and ground tracks.
- **Satellites:** CelesTrak OMM cache (24 h refresh), SGP4/SDP4 tracking,
  active-satellite telemetry with **AOS/LOS UTC times**, next passes, range
  rate/Doppler, per-satellite frequencies.
- **Video output:** RP2350 HSTX HDMI/DVI, runtime-selectable display modes from
  640x480 up to 1920x1080 with dithering; VNC (RFB, port 5900) runs alongside.
- **HDMI audio:** 48 kHz stereo output; test tone, 3-note satellite in-range alert
  (off / once / insistent: 3 chimes, then every 15 s for the first minute while
  in range), baked/uploaded PCM WAV playback, and Morse code notification alerts (700 Hz;
  SMS alert `... -- ...` at 20 WPM, message text at 40 WPM; configurable).
- **MQTT:** plain LAN MQTT (port 1883, no TLS) notifications shown as boxes or
  glyphs on every view, plus satellite status telemetry and rise/set events.
- **Web UI:** configuration page + remote-control page; live remote/VNC changes
  are RAM-only until Save to avoid HDMI drop-outs.

![pi2whdmi](screenshots/pico2w-with-hdmi.jpg)

## Screenshots

All screenshots are from the 1024x600 16-colour display mode:

Flat map with grayline, ground track, weather overlay and telemetry:

![Flat map](screenshots/flat-map.png)

3D globe:

![3D globe](screenshots/globe.png)

Sky scope with pass path and Sun/Moon markers:

![Sky scope](screenshots/scope.png)

Pass-plan elevation profiles:

![Pass plan](screenshots/pass-plan.png)

MQTT notification boxes, center message and bell glyph:

![MQTT notifications](screenshots/mqtt-notifications.png)

---

## Using Pico-Shack

### Configuration page (`/`)

Open `http://<pico-ip>/` to configure:
- Wi-Fi SSID/password, NTP server, callsign, QTH lat/lon, timezone
- Display mode/dither, weather overlay + units, default map view, special
  slideshow views/interval, globe center/zoom, Doppler frequency
- Satellite data URL, tracked/active satellites, footprint/info/ground-track
  behaviour
- HDMI audio on/off, volume, satellite in-range alert mode (off/once/insistent),
  WAV upload and sample path,
  Morse notification text/alert options
- MQTT broker host/port/user/password, subscribe topic, publish topics, status
  telemetry interval and event publishing

Press **Save** to persist settings to `/settings.txt` and `/sat_cfg.txt`.
Changing Wi-Fi settings reboots the device. Remote-control/VNC live changes are
intentionally not written to flash until you Save.

### Remote control page (`/remote`)

Buttons for views, special slideshow, weather, active/tracked satellites,
footprints, info location, ground track, globe/aurora pan/zoom/center, audio
test tone/alert/sample, stop and volume. It polls `/remote/status` and disables
controls while the device is booting/offline.

### VNC and keyboard

VNC server runs on port **5900** (no password, trusted LAN). When using VNC or a
keyboard: `n`/`p` previous/next active satellite, `t` toggle tracking, `T` track
all, `a` untrack active, `f` cycle footprint, `i` cycle info location, `l`
toggle ground track, `v` switch views, `s` start special slideshow, `w` cycle
weather overlay, arrows and `+`/`-`/`0`/`c` pan/zoom/center globe or aurora.

### MQTT notifications

Configure a broker on the LAN (plain MQTT, port 1883, optional user/password;
no TLS). The default subscribe topic is `pico-shack/notify`. Payloads are JSON:

```json
{"type":"box","title":"Doorbell","text":"Front door","seconds":10,"position":"tl"}
{"type":"glyph","icon":"bell","seconds":5,"position":"tr"}
{"type":"box","title":"Notice","text":"Dinner is ready","seconds":15,"position":"center"}
```

- `position`: `tl`, `tr`, `bl`, `br` or `center`; omitted places into a free
  corner, then replaces the oldest corner when four are active.
- `seconds`: 1-3600 (default 10).
- Four corner slots + one separate center slot.
- Optional Morse audio on notification arrival: `audio_morse_alert` plays a
  slow `S M S` (`... -- ...`, 20 WPM with pauses); `audio_morse_text` plays the
  message text at 40 WPM (both off by default in settings).

Published topics (defaults `pico-shack/status`, `pico-shack/events`):
- `sat_status`: periodic JSON per tracked satellite with `norad`, `name`, `az`,
  `el`, `altKm`, `rangeKm`, `above`, `active` (interval disabled by default,
  configurable minimum 10 s).
- `sat_rise` / `sat_set`: JSON events for all tracked satellites crossing the
  horizon, with `active:true` for the active satellite.

### Display modes

The web UI selects among 14 runtime modes (640x480 up to 1920x1080, 16/4/2/1
bpp). Higher modes need more memory and lower colour depth; 1280x960 is not
available. 1920x1080 is 30 Hz (TVs only; many PC monitors reject it), leaves
very little heap, and has the most Wi-Fi/HDMI interference. 1024x600 16-colour
is the tested default.

---

## Troubleshooting

- **No picture / monitor does not lock:** give the monitor time to wake on the
  splash screen; power-cycle the monitor/Pico; try a lower display mode (serial
  `mode 0` at 115200 baud works even without Wi-Fi).
- **Wi-Fi will not connect:** move the Pico very close to the access point and
  try a lower mode (see the interference note at the top). On failure the setup
  AP `pico-shack-setup` starts after about 20 s; the splash explains it.
- **NTP stays waiting:** NTP sync can occasionally miss the first reply; reboot
  the Pico or configure a different NTP server on the config page.
- **VNC:** port 5900, no authentication; reconnect the viewer after changing the
  display mode (framebuffer geometry changes).
- **Space Weather fetch:** may be slow or unavailable depending on internet
  access to HamQSL/NOAA; other views continue to work.

---

## License and notices

Pico-Shack firmware and documentation: **Copyright 2026 Jörgen Overgaard**.
See [LICENSE](LICENSE) for the project license and
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) for third-party component
attributions (libsgp4, DejaVu font, pico_hdmi, Natural Earth, Arduino-Pico/Pico
SDK/lwIP/etc.).
