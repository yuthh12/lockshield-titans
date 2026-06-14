# LockShield Titans

Simple control and monitoring for lock hardware using ESP32 / ESP32-CAM and a Python companion app.

## Overview

This repository contains firmware sketches for ESP32-based devices and a small Python application to interact with them.

Included files
- `esp32.ino` - ESP32 firmware (non-camera) sketch
- `esp32cam.ino` - ESP32-CAM firmware sketch
- `app.py` - Python companion application / server

## Hardware

- ESP32 development board (or ESP32-CAM if using `esp32cam.ino`)
- Optional: camera module for ESP32-CAM, servos/relays for locking mechanism, sensors as required

## Quick Start

1. Configure the sketches
   - Open `esp32.ino` or `esp32cam.ino` in the Arduino IDE or PlatformIO.
   - Edit Wi‑Fi, server, or device-specific constants at the top of the sketch as needed.

2. Flash the firmware
   - In Arduino IDE: select the appropriate ESP32 board, COM port, then click Upload.
   - For PlatformIO: select the correct environment and run `PlatformIO: Upload`.

3. Run the Python app
   - Ensure you have Python 3.8+ installed.
   - Inspect `app.py` for required Python dependencies. If a `requirements.txt` is added later, install with:

```
pip install -r requirements.txt
```

   - Start the app:

```
python app.py
```

4. Connect devices to the app or cloud endpoints as configured in the sketches.

## Development notes

- Keep Wi‑Fi credentials and secrets out of version control — use environment variables or a local config file.
- If you add dependencies, create a `requirements.txt` for reproducibility.

## Contributing

PRs and issues are welcome. Describe hardware, repro steps, and expected behavior.

## License

Add a `LICENSE` file if you plan to open-source this project.