# Vogel-Spion

Web camera for a Raspberry Pi Zero W + Camera Module 3 (NoIR) in a nest box.
Open `http://<pi-name>.local:8000/` in a browser on the home network:

- **Live view** (MJPEG, 1280×720 @ 10 fps, hardware encoded)
- **Take photo**: full 12 MP still, shown in the browser to save on the PC (nothing stored on the Pi)
- **Focus**: continuous autofocus or a fixed lens position (slider)

The camera is only switched on while the page is visible. Hiding the tab or minimising
the window closes the stream, and the Pi turns the camera off 3 s later.

## Hardware

| Part | Used here |
|---|---|
| Computer | Raspberry Pi Zero W (2.4 GHz Wi-Fi only) |
| Camera | Raspberry Pi Camera Module 3 **Wide NoIR** (`imx708_wide_noir`, 120°, autofocus), on the Zero's 22-pin camera cable |
| OS | Raspberry Pi OS Lite, Debian 13 "Trixie" |

### Power supply (solar)

| Part | Used here |
|---|---|
| Solar panel | Jsdsolar monocrystalline panel, 6 V / 7 W |
| Charger | CN3791 MPPT solar charge controller, 1 cell (3.7 V → 4.2 V), **6 V version** to match the panel |
| Cells | 3 × Samsung INR18650-35E (3500 mAh), in parallel |
| Cell holder | 3 × 18650 holder, wired in parallel |
| Protection | 1S Li-ion BMS/PCM board (6 MOSFETs): over-charge, over-discharge, short circuit |
| 5 V supply | XL6019 DC-DC step-up converter, set to 5.1 V |

```
solar panel 6 V ─► CN3791 MPPT ─► BMS P+/P- ◄─► BMS B+/B- ─► 3 × 18650 (parallel)
                                       │
                                       └─► XL6019 boost (5.1 V) ─► Pi Zero W (PWR IN)
```

- **Before connecting the Pi,** adjust the XL6019 output to 5.1 V with a multimeter. It can
  output much more than 5 V out of the box, which would destroy the Pi.
- **Before putting cells in parallel,** charge them to the same voltage (within ~0.1 V).
  Otherwise a large current flows between them.

Energy budget (estimates, not measured):

- **Battery:** 3 × 3.5 Ah × 3.6 V ≈ 38 Wh, or about 32 Wh usable after the boost converter.
- **Pi idle with Wi-Fi:** about 0.4–0.6 W, i.e. 10–14 Wh per day. The camera only draws power
  while someone is watching; live streaming adds roughly 1 Wh per hour.
- **Run time:** a full battery lasts about 2.5 days without sun. The 7 W panel covers 24/7
  operation in the breeding season (March–July), but not in winter.

## Install on the Pi (Raspberry Pi OS Lite)

On the Pi:

```bash
sudo apt-get install -y git
git clone https://github.com/cbruelisauer/vogel-spion.git
cd vogel-spion && ./install.sh
```

`install.sh` installs `python3-picamera2` if missing, copies the app to `/opt/vogel-spion`,
and enables the `vogel-spion` systemd service. To update: `git pull && ./install.sh`.

Logs: `journalctl -u vogel-spion -f`

`install.sh` also hardens the Pi for running unattended (files in [system/](system/)):

- **Wi-Fi power save off.** Power saving makes the Pi Zero W drop off the network.
- **Persistent logs** (max 50 MB), so `journalctl -b -1` shows what happened before a crash or reboot.
- **Hardware watchdog:** the Pi reboots by itself if the system hangs.
- **Wi-Fi watchdog:** if the router doesn't answer, Wi-Fi is restarted every 3 minutes, and
  the Pi reboots after 15 minutes without a connection. See `journalctl -t wifi-watchdog`.

Booting takes about 2.5 minutes on a Pi Zero W before it is reachable.

## Settings

Edit `/etc/default/vogel-spion`, then run `sudo systemctl restart vogel-spion`. See
[vogel-spion.default](vogel-spion.default) for all options (resolution, fps, focus, flip, …).

## IR light (optional)

Not needed for the app to work. Once an IR light is connected through a MOSFET to a GPIO pin,
set `VOGEL_IR_GPIO=<BCM pin>`. The light is then on exactly while the camera is on.
If the variable is empty, or the GPIO can't be used, the app runs without it.
