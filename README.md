# JATAYU

Camera-free RF sensing for hazardous or inaccessible spaces: Wi-Fi CSI from an ESP32-S3, processed offline on a Raspberry Pi 4B, with a human review workflow.

**Winner, KODIKON 6.0 (November 2026)**

## The problem

After a collapse, fire or gas leak, responders need to know where to look first, but cameras fail in smoke, darkness and rubble, and a cloud connection may not exist. Wi-Fi signals pass through many obstacles, and small periodic changes in Channel State Information (CSI) can hint that something in the space is moving rhythmically.

JATAYU is an **experimental decision-support demonstrator**. It does not identify survivors, detect breathing in a medically meaningful way, certify gas safety, or give exact position or depth. A periodic RF pattern is an observation for an operator to review, not proof of a person.

## How it works

```mermaid
flowchart LR
    AP["2.4 GHz router / transmitter"] -->|Wi-Fi packets| RX["ESP32-S3 CSI node"]
    RX -->|"USB serial, CSI1 lines"| PI["Raspberry Pi 4B: DSP, fusion, SQLite, API"]
    ARD["Arduino UNO / Mega: MQ gas sensor, keypad, LCD"] <-->|"USB serial, NDJSON"| PI
    PI -->|"REST / WebSocket"| UI["Operator console (laptop or phone)"]
```

- The ESP32-S3 firmware filters to the expected access point, tags every CSI frame with sequence number, RSSI, noise and channel, and streams it over USB.
- The backend drops corrupt packets, masks guard subcarriers, averages to 10 Hz, whitens each subcarrier, rejects windows with gross movement, and picks the most periodic PCA component.
- Every second a 30 s window is band-passed and scored on rhythm, focus and strength. Packet loss measured from the sequence numbers lowers the data-quality grade.
- `jatayu/fusion.py` maps this to RF states plus a quality grade. The gas channel is reported separately as raw ADC counts, never ppm.
- Observations, incidents, commands and node health are stored in SQLite and shown in the operator console, which runs fully offline.

Full detail: [architecture](docs/architecture.md), [system guide](docs/system-guide.md), [ESP32 node](docs/esp32-node.md), [failure modes](docs/failure-modes.md).

## Tech stack

| Part | Tools |
|---|---|
| Firmware | ESP-IDF (C) on ESP32-S3, Arduino sketches for UNO and Mega |
| Backend | Python, Starlette, Uvicorn, NumPy, SciPy, pyserial, SQLite, optional scikit-learn |
| Console | React, TypeScript, Vite, Tailwind (`console/`), plus a no-build page in `dashboard/` with Three.js |
| Edge | Raspberry Pi 4B, systemd unit in `tools/jatayu.service` |

## Repository layout

| Folder | Contents |
|---|---|
| `firmware/` | ESP32-S3 CSI node (protocol v1: sequence numbers, health counters, raw stream) |
| `backend/` | CSI DSP and the JATAYU layer (Arduino link, SQLite, fusion, incidents, REST/WebSocket), tests |
| `arduino/` | UNO and Mega field controller sketches, self test |
| `console/`, `dashboard/` | Operator console and the original signal view |
| `tools/` | PowerShell setup, build, flash and run scripts |
| `docs/` | Architecture, hardware, firmware setup, calibration, demo script |

## Run it

Without hardware (everything is badged "simulated"):

```bash
cd backend
pip install -r requirements.txt
python app.py --simulate
python -m pytest tests          # needs: pip install pytest httpx
```

Open `http://127.0.0.1:8000`. The signal view is also at `/csi`. On Windows: `.\tools\start-demo.ps1 -Simulate`.

With hardware:

1. Flash the ESP32-S3 with `.\tools\build-flash.ps1` (add `-Console usb` for boards with only native USB). See [firmware setup](docs/firmware-setup.md).
2. Run `python app.py` (auto-detects the ESP32; add `--arduino-port /dev/ttyACM0` for the Arduino, or `--arduino-port none`).
3. On the Pi, run `python app.py --host 0.0.0.0` and browse to `http://<pi-ip>:8000`.
4. Record a 30 s empty-room baseline from the console ([calibration](docs/calibration.md)).

Labelled raw trials: `python capture_raw.py --label empty_room --duration 300`.

## Status

| Area | State |
|---|---|
| CSI DSP, calibration, console | Working |
| ESP32 firmware v3.1 | Streaming to the Pi over native USB (5 to 70 packets/s via a laptop hotspot, target 100) |
| Backend JATAYU layer and API | Running on the Pi with live CSI; tests cover simulation, serial read loops and hard limits |
| Arduino UNO firmware (MQ-135, keypad) | Written; keypad mapping confirmed |
| Multi-node ingestion, localisation | Not started (research goals) |

Accuracy, range or sensitivity will only be quoted after measuring them with a defined protocol and enough trials.

## Team

Built by the JATAYU team for KODIKON 6.0. The repository is owned by Yuvraj Pateria; the original RescueSense CSI demo it grew from was started by Pratonic.

**My role (Amogh Sharma):** led the hardware bring-up and built the live ESP32 to Raspberry Pi data path, the UNO firmware and keypad integration, and the signal visualisation work.
