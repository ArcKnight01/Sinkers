<h1 align="center">Sinkers – MIT BWSI AUV Challenge</h1>

<p align="center">
  <a href="https://www.python.org/"><img src="https://img.shields.io/badge/Python-3.x-3776AB" alt="Python 3" /></a>
  <a href="https://opencv.org/"><img src="https://img.shields.io/badge/OpenCV-cv2-5C3EE8" alt="OpenCV" /></a>
  <a href="#license"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT License" /></a>
</p>

Flight software, camera processing and front-seat/back-seat communication for a BlueFin Sandshark AUV navigating a buoy field. Developed for the MIT Lincoln Laboratory **Beaver Works Summer Institute** (BWSI) Autonomous Underwater Vehicle Challenge.

**Key Dependencies:** [NumPy](https://numpy.org/), [OpenCV](https://opencv.org/), [pyserial](https://pyserial.readthedocs.io/)

**Project page:** [aidanrc.com/mit-bwsi-auv-challenge](https://www.aidanrc.com/mit-bwsi-auv-challenge)

## Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [Dependencies](#dependencies)
- [File Structure](#file-structure)
- [Key Files](#key-files)
- [References](#references)
- [Authors and Contributors](#authors-and-contributors)
- [License](#license)
- [Notes](#notes)

## Overview

In the BWSI AUV Challenge, teams design, build and program a BlueFin Sandshark AUV to navigate a buoy field course. This repository contains the flight software, sensor drivers, control logic, mission automation and test protocols used by the team's AUV.

### Hardware Architecture

The AUV uses a modular architecture:

- **Hull/Buoyancy:** pressure-rated cylinder with sealed through-hull wiring and a main battery pack (physical structure).
- **Propulsion & Steering:** thrusters for forward/reverse and vertical motion, and rudders for yaw control (PWM thruster drivers).
- **Sensors:** IMU for orientation, depth/pressure sensor, optional sonar/pinger, and cameras for vision (I²C/SPI/CSI/USB).
- **Compute:** embedded computer (e.g., Raspberry Pi 4B+) running Python and C++ control software (GPIO, I²C, SPI).
- **Power:** 12 V battery with 5 V logic regulator; common ground and waterproof connectors (power distribution).

### Pinout Summary

The original BlueFin Sandshark hardware uses the following pin mappings. If you modify the wiring or use a different board, update these accordingly.

- **Thrusters:** GPIO 12, GPIO 13, GPIO 18, GPIO 19 — PWM channels for left, right and vertical thrusters.
- **IMU (I²C):** SDA → GPIO 2; SCL → GPIO 3 — 9-DOF orientation sensor.
- **Depth sensor:** SPI/I²C bus (config-dependent) — pressure sensor for depth.
- **Cameras:** CSI or USB ports — Pi camera module.
- **Safety switches:** additional GPIO lines — battery cutoff and kill-switch (verify wiring).

### Control Loop

The overall control loop for an autonomous mission:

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

Although the core loop remains, this repository only implements the camera and communication utilities. The full autonomy and control algorithms reside in the main Sinkers repository.

## Installation

### Clone Repository

```bash
git clone https://github.com/ArcKnight01/Sinkers.git
cd Sinkers
```

Team upstream: [22BobbyW/Sinkers](https://github.com/22BobbyW/Sinkers).

### Install Dependencies

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install python3-pip python3-gpiozero python3-opencv
pip3 install numpy opencv-python pyserial
```

### Calibrate Sensors

Run the calibration scripts (if available) to zero your IMU and depth sensor:

```bash
python3 scripts/calibrate_imu.py
python3 scripts/check_depth_sensor.py
```

## Usage

Run a mission with a configuration file ([source](https://github.com/ArcKnight01/Sinkers/blob/HEAD/README.md#L115-L120)):

```bash
python3 main.py --mode autonomous --config configs/mission1.yaml
```

Use `--mode manual` for tele-operation. Logs are saved under `logs/YYYY_MM_DD_HHMMSS/` for post-run analysis.

To analyze results, use `MissionReconstruction.py` and Jupyter notebooks to reconstruct missions, plot trajectories and evaluate performance. See the `analysis/` folder for examples.

### Demonstration Videos

Test runs from the AUV challenge playlist:

- **Test Run #2** — early trial navigating buoys: [![Run 2](https://img.youtube.com/vi/rft1sYsLbGc/0.jpg)](https://www.youtube.com/watch?v=rft1sYsLbGc)
- **Test Run #3** — improved run with slower speed: [![Run 3](https://img.youtube.com/vi/z71xyqpF_E0/0.jpg)](https://www.youtube.com/watch?v=z71xyqpF_E0)
- **Test Run Fail** — failure mode demonstration: [![Fail](https://img.youtube.com/vi/G_wWVP8iRcc/0.jpg)](https://www.youtube.com/watch?v=G_wWVP8iRcc)

## Dependencies

- [Python 3.x](https://www.python.org/)
- [NumPy](https://numpy.org/)
- [OpenCV (`opencv-python`)](https://pypi.org/project/opencv-python/)
- [pyserial](https://pyserial.readthedocs.io/)
- `python3-gpiozero` (Raspberry Pi GPIO)
- [`pynmea2`](pynmea2/) (vendored copy)
- Various sensor libraries

## File Structure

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

## Key Files

- [`Image_Processor.py`](Image_Processor.py): Captures images from the Pi camera or simulation and detects buoys.
- [`MissionReconstruction.py`](MissionReconstruction.py): Reconstructs mission logs for analysis.
- [`Sandshark_Interface.py`](Sandshark_Interface.py): TCP server/client for command and telemetry exchange between the front-seat (payload) and back-seat (navigation) computers; handles socket communication and message queuing.
- [`cam_util.py`](cam_util.py), [`camera_util.py`](camera_util.py), [`pool_cam_util.py`](pool_cam_util.py): Helpers for pixel-to-angle conversion and buoy detection.

## References

- [MIT BWSI AUV Challenge project page](https://www.aidanrc.com/mit-bwsi-auv-challenge)
- [Team upstream repository — 22BobbyW/Sinkers](https://github.com/22BobbyW/Sinkers)

## Authors and Contributors

- Aidan Carrier: Team member.
- Bobby Wang: Team member.
- Naomi Naranjo: Team member.
- Matthew Weng: Team member.

Together, the team coded an autonomous underwater vehicle to navigate a buoy field course for the AUV Challenge course at MIT Beaver Works Summer Institute.

**Acknowledgements:** thanks to the MIT BWSI instructors and mentors (especially Madeleine Miller and Joseph Edwards), BWSI director Joel Grimm, and TA Joseph Ntaimo.

## License

This project is released under the MIT License. No `LICENSE` file is present in the repository.

## Notes

- `scripts/`, `configs/`, `analysis/` and `main.py` referenced in Installation/Usage are not present in this repository; they may live in the main team repository.
- Branch [`local-testing-2021`](https://github.com/ArcKnight01/Sinkers/tree/local-testing-2021) holds 2021 local testing edits (`cam_util.py` returns centers and runs the camera test plot on import; new `labs/cam_util_old.py`, `labs/controller_private.py`). **Needs review**: merge into `main` or discard.
