<h1 align="center">Sinkers – MIT BWSI AUV Challenge</h1>

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.x-3776AB" alt="Python 3" /></a>
  <a href="https://opencv.org/"><img src="https://img.shields.io/badge/OpenCV-cv2-5C3EE8" alt="OpenCV" /></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License" /></a>
</p>

**Key Dependencies:** [NumPy](https://numpy.org/), [OpenCV](https://opencv.org/), [pyserial](https://pyserial.readthedocs.io/)

Camera, buoy-detection and front-seat/back-seat communication software for a BlueFin Sandshark AUV navigating a buoy field in the MIT BWSI AUV Challenge.

## Table of Contents

- [Description](#description)
- [Hardware Architecture](#hardware-architecture)
- [Wiring](#wiring)
- [Software Architecture](#software-architecture)
- [Dependencies](#dependencies)
- [Setup & Duplication Guide](#setup--duplication-guide)
- [Usage](#usage)
- [Demonstration Videos](#demonstration-videos)
- [Authors and Contributors](#authors-and-contributors)
- [Acknowledgements](#acknowledgements)
- [References](#references)
- [License](#license)

## Description
The **Sinkers** project was developed for the MIT Lincoln Labs **Beaver Works Summer Institute** (BWSI) Autonomous Underwater Vehicle Challenge.  In this competition teams design, build and program a BlueFin Sandshark AUV to navigate a buoy field course.  This repository contains the flight‑software, sensor drivers, control logic, mission automation and test protocols used by the team’s AUV. For additional context and media, see this project page [https://www.aidanrc.com/mit-bwsi-auv-challenge
](https://www.aidanrc.com/mit-bwsi-auv-challenge)

## Hardware Architecture
This AUV uses a modular architecture with the following major subsystems:
| Subsystem        | Description                                                                 | Interface/Notes         |
|------------------|-----------------------------------------------------------------------------|-------------------------|
| **Hull/Buoyancy**| Pressure‑rated cylinder with sealed through‑hull wiring and a main battery pack | Physical structure      |
| **Propulsion & Steering** | Thrusters for forward/reverse and vertical motion; rudders for yaw control | PWM thruster drivers    |
| **Sensors**      | IMU for orientation, depth/pressure sensor, optional sonar/pinger, and cameras for vision | I²C/SPI/CSI/USB         |
| **Compute**      | Embedded computer (e.g., Raspberry Pi 4B+) running Python and C++ control software | GPIO, I²C, SPI          |
| **Power**        | 12 V battery with 5 V logic regulator; common ground and waterproof connectors | Power distribution      |

## Wiring

### Pinout Summary
The original BlueFin Sandshark hardware uses the following pin mappings.  If you modify the wiring or use a different board, update these accordingly.

| Device/Signal      | Pin(s)                        | Notes                                     |
|--------------------|-------------------------------|-------------------------------------------|
| **Thrusters**      | GPIO 12, GPIO 13, GPIO 18, GPIO 19 | PWM channels for left, right and vertical thrusters |
| **IMU (I²C)**      | SDA → GPIO 2; SCL → GPIO 3     | 9‑DOF orientation sensor |
| **Depth sensor**   | SPI/I²C bus (config‑dependent) | Pressure sensor for depth |
| **Cameras**        | CSI or USB ports              | Pi camera module |
| **Safety switches**| Additional GPIO lines         | Battery cutoff and kill‑switch (verify wiring) |


## Software Architecture
The code is written primarily in Python 3.x and depends on `numpy`, `opencv‑python` and various sensor libraries.  The repository currently contains camera processing utilities and a network interface for the BlueFin Sandshark front‑ and back‑seat computers.  Key modules include:

- **Image_Processor.py** – captures images from the Pi camera or simulation and detects buoys.
- **MissionReconstruction.py** – reconstructs mission logs for analysis.
- **Sandshark_Interface.py** – TCP server/client providing command and telemetry exchange between the ‘front seat’ (payload computer) and ‘back seat’ (navigation computer).  It handles socket communications and message queuing.
- **cam_util.py**, **camera_util.py**, **pool_cam_util.py** – helper functions for pixel‑to‑angle conversions and buoy detection.

### Data Flow

```mermaid
%%{init: {'flowchart': {'curve': 'step'}}}%%
flowchart LR
    CAM["Pi camera / BWSI_Sensor"] -->|frames| IMG["Image_Processor.py<br/>(cam_util.detect_buoys)"]
    IMG -->|"buoy angles"| BACK["BWSI_BackSeat.py"]
    BACK <-->|"state & commands"| CTRL["AUV_Controller.py"]
    BACK -->|"NMEA commands over TCP<br/>(BluefinMessages)"| IFACE["Sandshark_Interface.py"]
    IFACE -->|TCP| FRONT["BWSI_FrontSeat.py"]
    FRONT -->|"rudder & RPM"| VEH["BWSI_Sandshark.py"]
    FRONT -->|"NMEA telemetry"| BACK
    BACK -->|logs| REC["MissionReconstruction.py"]
```

### Control Loop
The overall control loop for an autonomous mission follows this logic:
```python
initialize all modules (hardware, sensors, control)
select mode (manual or autonomous)
while mission_not_done:
    sensor_data = sensors.read_all()
    if mode == "autonomous":
        command = autonomy.decide(sensor_data)
    else:
        command = manual_control.get_input()
    thrusters.set_command(command)
    log.write(sensor_data, command)
shutdown safe
```

Although the core loop remains, this repository only implements the camera and communication utilities.  The full autonomy and control algorithms reside in the main Sinkers repository.

### File Structure

<details>
<summary>Show file structure</summary>

```text
Sinkers/
├── Sinkers-20210729T213704Z-001/
├── data/
├── labs/
│   ├── cam_util_old.py
│   └── controller_private.py
├── pynmea2/
├── real/
│   └── frames/
├── AUV_Controller.py
├── BWSI_BackSeat.py
├── BWSI_BuoyField.py
├── BWSI_FrontSeat.py
├── BWSI_Sandshark.py
├── BWSI_Sensor.py
├── BluefinMessages.py
├── Image_Processor.py
├── MissionReconstruction.py
├── Sandshark_Interface.py
├── cam_util.py
├── camera_util.py
├── data_plotting.py
├── pool_cam_util.py
└── README.md
```

</details>

## Dependencies

- [Python 3.x](https://www.python.org/)
- [NumPy](https://numpy.org/)
- [OpenCV (`opencv-python`)](https://pypi.org/project/opencv-python/)
- [pyserial](https://pyserial.readthedocs.io/)
- `python3-gpiozero` (Raspberry Pi GPIO)
- [`pynmea2`](pynmea2/) (vendored copy)
- Various sensor libraries

## Setup & Duplication Guide
1. **Clone this repo:**

   ```bash
   git clone https://github.com/ArcKnight01/Sinkers.git
   cd Sinkers
   ```

2. **Install dependencies:**

   ```bash
   sudo apt update && sudo apt upgrade -y
   sudo apt install python3-pip python3-gpiozero python3-opencv
   pip3 install numpy opencv-python pyserial
   ```

3. **Calibrate sensors:**

   Run the calibration scripts (if available) to zero your IMU and depth sensor:

   ```bash
   python3 scripts/calibrate_imu.py
   python3 scripts/check_depth_sensor.py
   ```

4. **Run a mission:**

   Execute the main program with a configuration filehttps://github.com/ArcKnight01/Sinkers/blob/HEAD/README.md#L115-L120:

   ```bash
   python3 main.py --mode autonomous --config configs/mission1.yaml
   ```

   Use `--mode manual` for tele‑operation.  Logs are saved under `logs/YYYY_MM_DD_HHMMSS/` for post‑run analysis.

5. **Analyze results:**

   Use `MissionReconstruction.py` and Jupyter notebooks to reconstruct missions, plot trajectories and evaluate performance.  See the `analysis/` folder for examples.

## Usage

Start the front seat first, then the back seat, in separate terminals.

### `BWSI_FrontSeat.py` — vehicle simulator and TCP server

```bash
python3 BWSI_FrontSeat.py [PORT]
```

| Argument | Default | Description |
|---|---|---|
| `PORT` | `8042` | TCP port the `SandsharkServer` listens on |

### `BWSI_BackSeat.py` — buoy detection and autonomy client

```bash
python3 BWSI_BackSeat.py [HOST] [PORT]
```

| Argument | Default | Description |
|---|---|---|
| `HOST` | `localhost` | Front-seat host to connect to |
| `PORT` | `8042` | Front-seat TCP port |

**Examples:**

```bash
# Simulated run on one machine
python3 BWSI_FrontSeat.py
python3 BWSI_BackSeat.py

# Back seat connecting to a front seat on another computer and port
python3 BWSI_BackSeat.py 192.168.1.20 9000
```

## Demonstration Videos
Below are test runs from our AUV challenge playlist.  Each thumbnail links to the corresponding YouTube video:

| Run | Embedded Video | Summary |
|----|---|---|
| **Test Run #2** | [![Run 2](https://img.youtube.com/vi/rft1sYsLbGc/0.jpg)](https://www.youtube.com/watch?v=rft1sYsLbGc) | Early trial navigating buoys  |
| **Test Run #3** | [![Run 3](https://img.youtube.com/vi/z71xyqpF_E0/0.jpg)](https://www.youtube.com/watch?v=z71xyqpF_E0) | Improved run with slower speedview |
| **Test Run Fail** | [![Fail](https://img.youtube.com/vi/G_wWVP8iRcc/0.jpg)](https://www.youtube.com/watch?v=G_wWVP8iRcc) | Failure mode demonstration |

## Authors and Contributors

- Aidan Carrier: Team member.
- Bobby Wang: Team member.
- Naomi Naranjo: Team member.
- Matthew Weng: Team member.

Together, the team coded an autonomous underwater vehicle to navigate a buoy field course for the AUV Challenge course at MIT Beaver Works Summer Institute.

## Acknowledgements
Thanks to the MIT BWSI instructors and mentors (especially Madeleine Miller and Joseph Edwards), BWSI director Joel Grimm, and our awesome TA Joseph Ntaimo, and to our teammates Aidan Carrier, Bobby Wang, Naomi Naranjo, and Matthew Weng for their contributions.

## References

- [MIT BWSI AUV Challenge project page](https://www.aidanrc.com/mit-bwsi-auv-challenge)
- [Team upstream repository — 22BobbyW/Sinkers](https://github.com/22BobbyW/Sinkers)

## License
This project is released under the **MIT License**

---
