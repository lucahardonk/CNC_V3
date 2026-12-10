# CNC V3

My second CNC: a larger kit machine (QueenBee Pro style) that I assembled and wired myself, with my own web app for 2D CAD, G-code generation and sending jobs to GRBL, and a wireless ESP8266 controller.

![Type: Personal project](https://img.shields.io/badge/Type-Personal%20project-blue)
![Status: Working prototype](https://img.shields.io/badge/Status-Working%20prototype-orange)
![Category: Robotics](https://img.shields.io/badge/Category-Robotics-red)
![GRBL 1.1h](https://img.shields.io/badge/GRBL-1.1h-lightgrey)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![ESP8266](https://img.shields.io/badge/ESP8266-NodeMCU-E7352C)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

![CNC V3 poster: the kit-built 3-axis CNC with its spindle and drag chains](project_poster.png)

## 📚 Contents

- [Project Description](#project-description)
- [How it works](#operation)
- [Technology and engineering decisions](#technology)
- [Project structure](#structure)
- [File guide](#files)
- [Installation and setup](#setup)
- [Project photos](#photos)
- [Hardware and components](#hardware)
- [Authors and contributions](#authors)
- [Future work](#future)

<a id="project-description"></a>
## 🎯 Project Description

CNC V3 is the upgrade of my self-made [CNC V2](https://github.com/lucahardonk/CNC_V2). I wanted a **bigger, more professional machine** that could at least **cut through light metal** and that was **spacious enough to make mobile robot chassis**.

This time I bought a **kit**, but I still did **all the assembly and wiring**. It was cool to see the similarities with my own build. However, this machine suffered, and still suffers, a lot from **electromagnetic interference (EMI) on the long cables**, so I rebuilt the electronic control part a couple of times (see the [Engineering Spotlight](#technology)).

On the software side I wrote my own tools: a **web app** with 2D CAD, per-layer G-code generation, a 3D viewer and a serial sender, plus a **wireless bridge** on an ESP8266 to control the machine from a browser or a PS4 joystick.

<a id="operation"></a>
## ⚙️ How It Works

There are two independent ways to drive the machine. They are used **one at a time**, because the Arduino Uno has only one serial port.

**1. CAD + Sender web app (PC, Docker)**
1. Create a project with its stock size, then draw in the 2D CAD (lines, rectangles, circles, arcs, splines, text) or import DXF and SVG files.
2. Assign each layer its cutting parameters (tool, material, depth).
3. Generate the G-code per layer and check the toolpath in the preview and the **3D stock viewer**.
4. Send it to GRBL over USB, with jog controls and a GRBL console. Without a serial port, the backend starts in **simulation mode** (`SIM` badge).

**2. Wireless control (ESP8266)**
1. Connect to the open Wi-Fi network **CNC-Remote** and open `http://192.168.4.1`.
2. The page built into the firmware shows a **DRO** (work and machine position, GRBL state, pins, overrides) and offers **jog**, **G-code streaming** with automatic pause on errors, an **air cut** of the job outline at safe height with the spindle off, a **3D G-code viewer** and an **E-STOP**.

<a id="technology"></a>
## 🛠️ Technology and Engineering Decisions

| Technology or component | Role in this build | What I personally did |
| --- | --- | --- |
| CNC kit (QueenBee Pro style) | Mechanical frame, rails, spindle | Assembled and wired the whole machine |
| Arduino Uno + GRBL 1.1h | Motion controller | Flashed GRBL and tuned the settings (`docs/grbl_settings_reference.txt`) |
| Opto-isolation | Protects inputs from false triggers | Opto-isolated the door and limit switches |
| Closed-loop FOC stepper drivers | Drive the motors and correct position | Replaced the original drivers, still on step/dir |
| FastAPI + SQLite + pyserial | Backend: projects, G-code generator, serial sender | Wrote the API, the G-code generator and the GRBL service |
| React | CAD canvas, layers, viewer, machine control | Wrote the CAD tools, constraints and dimensions, DXF/SVG import, jog and console |
| NodeMCU ESP8266 + BSS138 level shifter | Wi-Fi bridge between browser and GRBL | Wrote the firmware with its web page and wired it to the Uno |
| Docker Compose | Deployment on the PC | One container on port 5550, data in a `./data` volume |

### 🔍 Engineering Spotlight: Fighting EMI on long cables

**Why it mattered:** on a machine this size the motor and limit switch cables are long, and the noise they pick up showed up as **false triggers** and as **missed (or added) steps**, so the tool drifted from the intended path.

**Implementation:** I attacked it in stages:
1. **Opto-isolated** all the inputs that gave false triggers: the door and the limit switches. The false alarms stopped, but missed steps continued.
2. Switched to **closed-loop FOC drivers** for the stepper motors. I thought I could still use the synced step and dir signals to control them, and the missed steps did go down, but they didn't disappear.
3. **Next attempt:** use the **RS485** line of each driver to sync them, square the gantry and do more advanced error correction. This kind of communication isn't made for very precise movement, but I think there is an acceptable compromise between reliability and precision.

<a id="structure"></a>
## 🔧 Project Structure

```
PC (Docker, port 5550)                         Phone / PC browser or PS4 joystick
 React CAD + viewer                                        │ Wi-Fi (AP "CNC-Remote")
   │ REST + WebSocket                                      ▼
 FastAPI ── G-code generator               NodeMCU ESP8266 (web UI in firmware)
   │ USB serial 115200                                     │ serial 115200 via BSS138
   └──────────────▶ Arduino Uno + GRBL 1.1h ◀──────────────┘
                          │ step / dir
                          ▼
              Closed-loop FOC drivers ──▶ stepper motors
              (door and limit switches opto-isolated)
```

<a id="files"></a>
## 📁 File Guide

| File or folder | Why open it? |
| --- | --- |
| [`backend/services/gcode_generator.py`](backend/services/gcode_generator.py) | How CAD layers become G-code |
| [`backend/services/grbl_service.py`](backend/services/grbl_service.py) | Serial connection, streaming and simulation mode |
| [`backend/routers/`](backend/routers) | API: projects, layers, entities, DXF, tools, export, GRBL |
| [`frontend/src/components/cad/`](frontend/src/components/cad) | CAD canvas, tools, constraints, DXF/SVG import, toolpath preview |
| [`frontend/src/components/viewer3d/StockViewer.jsx`](frontend/src/components/viewer3d/StockViewer.jsx) | 3D view of the stock |
| [`firmware/`](firmware) | GRBL for the Uno and the ESP8266 wireless bridge, with wiring tables |
| [`docker-compose.yml`](docker-compose.yml) | Port, serial device and data volume |
| [`TEST_CAD_GUI.md`](TEST_CAD_GUI.md) | GUI tests of points, constraints and dimensions (not tested on the real CNC) |
| [`docs/grbl_settings_reference.txt`](docs/grbl_settings_reference.txt) | GRBL settings reference |
| [`V2/`](V2) | Files from the earlier setup: GRBL/UGS backups, Mach3, test cuts |
| `media/` | Photos of the build and of the cuts |

<a id="setup"></a>
## 🚀 Installation and Setup

**Requirements:** Docker with Docker Compose; an Arduino Uno with GRBL **1.1h** (the status format, `$J=` jog and real-time overrides don't exist in 0.9); optionally a NodeMCU ESP8266 and a BSS138 level shifter for wireless control.

1. **Prepare:** flash GRBL 1.1h on the Uno following [`firmware/arduino_uno_grbl/README.md`](firmware/arduino_uno_grbl/README.md).
2. **Configure:** the default serial port is `/dev/ttyACM0` at 115200 baud (`SERIAL_PORT`, `SERIAL_BAUD` in `docker-compose.yml`). With the CNC connected, uncomment the `devices:` section.
3. **Run:**
   ```bash
   git clone https://github.com/lucahardonk/CNC_V3.git
   cd CNC_V3
   docker compose up --build
   ```
   Then open `http://localhost:5550`.
4. **Verify:** without a serial port the app shows the `SIM` badge; with the CNC connected, the console shows the GRBL status and jog moves the machine.

Without Docker: `pip install -r backend/requirements.txt`, `cd frontend && npm install && npm run build && cd ..`, then `python3 main.py`.

For wireless control, flash the bridge following [`firmware/esp32_wireless_bridge/README.md`](firmware/esp32_wireless_bridge/README.md). While the bridge is running, the Uno's USB must not be connected to the PC.

<a id="photos"></a>
## 🖼️ Project Photos

![Aluminium frame of the CNC table being assembled in a room](media/frame_assembly.jpg)

*The start of the build: the aluminium frame of the machine table.*

![The finished CNC in the garage, spindle over a large spoilboard](media/machine_overview.jpg)

*The machine assembled and wired in the garage. The drag chains carry the long cables that caused the interference problems.*

![The CNC with a board clamped on the bed](media/machine_clamped_stock.jpg)

*A large board clamped on the bed, showing the working area.*

![The CNC milling the Hardonk Industries sign in wood](media/cutting_sign_wood.jpg)

*Cutting the "Hardonk Industries" sign in wood.*

![The finished Hardonk Industries wood sign standing in a room](media/sign_wood_finished.jpg)

*The finished wood sign.*

![HI (Hardonk Industries) logo carved on a light panel](media/hi_logo.jpg)

*The HI logo carved.*

<a id="hardware"></a>
## 🧩 Hardware and Components

| Component | Quantity | Function |
| --- | ---: | --- |
| CNC kit (QueenBee Pro style), 3 axes | 1 | Frame, rails, gantry and spindle |
| Arduino Uno with GRBL 1.1h | 1 | Motion controller |
| Closed-loop FOC stepper drivers | 1 per motor | Drive the steppers with position feedback |
| Opto-isolators | on door and limit-switch inputs | Block false triggers from noise |
| NodeMCU ESP8266 | 1 | Wi-Fi bridge and web interface |
| BSS138 level shifter | 1 | 3.3 V ↔ 5 V serial between ESP8266 and Uno |

<a id="authors"></a>
## 👤 Authors and Contributions

- **Luca Hardonk** assembled and wired the kit, redesigned the control electronics, and wrote the web app and the ESP8266 firmware.
- GRBL 1.1h by the [gnea/grbl](https://github.com/gnea/grbl) project.

<a id="future"></a>
## 🔭 Future Work

- **What I'd add:** RS485 communication with each driver, to sync them, square the gantry and correct errors.
