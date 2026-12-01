# 📡 SCION BLE Radar

A single-page BLE radar dashboard for the Arduino UNO Q. It runs entirely in a
browser at **http://localhost:7000** — no monitor, desktop session, X server or
external display is required.

## How it works

- The `arduino:web_ui` Brick serves `assets/index.html` plus its CSS/JS on port 7000.
- A local `ble-scanner` Brick runs a small background container that uses Bleak
  and the host Bluetooth D-Bus socket to listen for BLE advertising packets.
  It never connects to devices and does not use Wi-Fi.
- The scanner publishes snapshots to `data/ble_snapshot.json`. The Python app
  reads that file and exposes REST APIs used by the page.

## Run

```bash
arduino-app-cli app start ~/ArduinoApps/scion-ble-radar
```

Then open <http://localhost:7000> in any browser on the board (or
`http://<board-ip>:7000` from another device on the same network).

## Controls

- **START / STOP SCANNING** — controls the background scanner.
- **CLEAR HISTORY** — forgets devices currently in the rolling history window.
- **PAUSE RADAR** — freezes the sweep animation only.
- **TX POWER / PATH-LOSS N / RANGE** — tune the approximate distance model.
- **CALIBRATE TX** — derive TX power from a known distance and measured RSSI.

## Important limitations

- One Bluetooth receiver cannot measure direction. Dot bearings are stable,
  illustrative angles derived from the device address, **not** measurements.
- Distances are approximate RSSI estimates; reflections, antenna orientation,
  human bodies and device transmit power can change them dramatically.
- Bluetooth addresses may be randomized, so address counts are **not** people counts.
