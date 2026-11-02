# DX7L Firmware (OTA Releases)

Precompiled firmware binaries and map assets for **DX7L** — an ESP32-S3 Amateur Radio DX Spot Mapper and propagation monitor.

## Overview
DX7L connects in real time to the **PSKReporter.info** MQTT feed to plot live amateur radio propagation paths (FT8, FT4, CW, SSB, WSPR) on a world/regional map with band-colored great-circle arcs, Maidenhead grid overlays, and active band activity statistics.

## Hardware Target
- **MCU**: ESP32-S3 (16 MB Flash, 8 MB PSRAM)
- **Display**: 7-inch 800×480 RGB TFT with capacitive touch (`DX7L`) / 10-inch variant (`DX10L` maps included)

## Downloads & OTA Endpoints
- **Latest Version**: `v1.2.80`
- **OTA Binary**: [`dx7l.bin`](https://raw.githubusercontent.com/oh2fxd/dx7l-firmware/main/dx7l.bin)
- **Full Factory Image (Merged)**: [`dx7l.merged.bin`](https://raw.githubusercontent.com/oh2fxd/dx7l-firmware/main/dx7l.merged.bin)
- **OTA Manifest**: [`firmware.json`](https://raw.githubusercontent.com/oh2fxd/dx7l-firmware/main/firmware.json)
- **Map Assets**: [`maps/`](./maps) (800×480) and [`maps_dx10l/`](./maps_dx10l)
- **Changelog**: [`CHANGELOG.md`](./CHANGELOG.md)

## Flashing Instructions

### 1. Over-The-Air (OTA) Update
Use the built-in OTA updater in the DX7L settings screen or web interface to pull the latest release automatically.

### 2. USB / Serial Flashing (`esptool.py`)
Full factory image (bootloader + partitions + app at `0x0`):
```bash
esptool.py --chip esp32s3 --port /dev/ttyACM0 --baud 921600 write_flash 0x0 dx7l.merged.bin
```
Application binary only (at `0x10000`):
```bash
esptool.py --chip esp32s3 --port /dev/ttyACM0 --baud 921600 write_flash 0x10000 dx7l.bin
```

## License
Distributed under the [MIT License](./LICENSE). Copyright (c) 2026 OH2FXD (73 de OH2FXD!).
