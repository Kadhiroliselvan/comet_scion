# SCION BLE Radar

A single-page Bluetooth Low Energy radar dashboard for the Arduino UNO Q.
It uses the board's Bluetooth adapter to observe BLE advertising packets and
shows the active devices in a browser at `http://localhost:7000`. It does not
require an external monitor or X server.

This project is a **device-proximity visualization**, not a people-counting or
direction-finding system.

## Architecture

| Component | Purpose |
| --- | --- |
| `app.yaml` | Registers the Web UI and BLE scanner Bricks |
| `python/main.py` | Hosts the REST API and serves dashboard settings |
| `bricks/ble-scanner/scanner.py` | Uses Bleak/BlueZ to scan BLE advertisements |
| `bricks/ble-scanner/brick_compose.yaml` | Shares D-Bus and app data with the scanner container |
| `assets/` | HTML, CSS, and JavaScript dashboard |

The scanner writes `data/ble_snapshot.json`. The Web UI reads control settings
from `data/ble_control.json`, and `python/main.py` exposes `/api/devices`,
`/api/status`, and configuration endpoints. The dashboard polls the API every
500 ms.

The scanner is passive: it does not pair or connect to devices. It uses active
BLE scanning mode, which requests additional advertisement data when supported.

## Requirements

- Arduino UNO Q running Arduino App Lab/App CLI.
- A host Bluetooth adapter managed by BlueZ.
- An installed `bleak` plus D-Bus Python environment, as described by
  `bricks/ble-scanner/brick_compose.yaml`.
- Local network access to the UNO Q if browsing from another machine.

The configured container image and host D-Bus socket are the expected runtime
setup. Bluetooth must be powered on.

## Run

From the UNO Q, start the App:

```bash
arduino-app-cli app start ~/ArduinoApps/scion-ble-radar
```

Open:

```text
http://localhost:7000
```

For another device on the same network, use `http://<board-ip>:7000`.

## Dashboard controls

- **Start / Stop Scanning**: enable or disable BLE discovery.
- **Clear History**: reset the current session's device history.
- **Pause Radar**: freeze only the visual sweep animation.
- **TX Power**: set the expected RSSI at 1 metre.
- **Path-Loss N**: tune the indoor path-loss model.
- **Range**: set the outer radar ring in metres.
- **Calibrate TX**: derive TX power from a known distance and measured RSSI.

The RSSI window and active/history durations can also be configured from the
dashboard API.

## API summary

- `GET /api/devices` - latest devices and scanner snapshot.
- `GET /api/status` - scanner state, adapter state, statistics, and configuration.
- `POST /api/scan/start` - start scanning.
- `POST /api/scan/stop` - stop scanning.
- `POST /api/history/clear` - clear historical observations.
- `POST /api/config` - update the RSSI and history settings.
- `POST /api/calibrate` - calculate TX power from known-distance measurements.

## Measurement limitations

- One receiver measures RSSI, not direction or true position.
- Dot bearings are deterministic, illustrative hashes of the BLE address.
- Distance uses the log-distance path-loss equation. Furniture, people,
  reflections, antenna orientation, and transmit power affect the result.
- BLE devices can rotate addresses. The address count is **not** a person
  count and is not a stable identity.
- The dashboard shows observations, not verified occupancy or intent.

## Troubleshooting

- If the scanner reports an error or the adapter is off, verify Bluetooth
  power and BlueZ permissions.
- If no devices appear, confirm that nearby BLE devices are advertising.
- If every distance appears the same or too large, calibrate TX power at a
  known distance and adjust the path-loss exponent.
- If old devices remain visible, reduce the history window or use
  **Clear History**.

See the repository-level overview: [../README.md](../README.md).
