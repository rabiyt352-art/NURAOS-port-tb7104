# NuraOS Device Port: Lenovo Tab E7 (`lenovo-tb-7104i`)

[![Status](https://img.shields.io/badge/Status-Experimental%20%2F%20WIP-red?style=for-the-badge)](https://wiki.nura.eco)
[![Kernel](https://img.shields.io/badge/Kernel-Linux%203.18.79-blue?style=for-the-badge)](https://www.kernel.org/)
[![Architecture](https://img.shields.io/badge/Arch-armv7-lightgrey?style=for-the-badge)]()

> [!WARNING]
> **Early Development / Experimental Port**  
> Most hardware features—including Wi-Fi, Bluetooth, and 3D acceleration—are currently non-functional. This repository is intended for developers and contributors working on device bring-up, not for daily driving.

---

## Hardware Specifications

| Component | Specification |
| :--- | :--- |
| **Manufacturer** | Lenovo |
| **Model** | Tab E7 / Tab 7 Essential (`TB-7104I`) |
| **Codename** | `lenovo-tb-7104i` |
| **SoC** | MediaTek MT8321 |
| **CPU** | Quad-core 1.3 GHz ARM Cortex-A7 |
| **GPU** | ARM Mali-400 MP2 |
| **Display** | 7.0" TFT LCD (1024 × 600) |
| **Kernel** | Linux 3.18.79 (Downstream) |

---

## Feature Matrix

Hardware status reflects the current state tracked on the [Nura Wiki](https://wiki.nura.eco) device page.

| Category | Feature | Status | Notes |
| :--- | :--- | :--- | :--- |
| **Core** | Display / Framebuffer | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Console output functional |
| **Core** | Touchscreen | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Input registered properly |
| **Core** | Physical Buttons | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Power and volume keys functional |
| **Connectivity** | USB Networking | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | SSH/Telnet works in initramfs and booted OS |
| **Storage** | Internal eMMC | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Read/write supported |
| **Storage** | SD Card | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | External storage supported |
| **Multimedia** | Audio | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Speakers, microphone, and headset jack |
| **Sensors** | Accelerometer | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Screen orientation supported |
| **Connectivity** | Wi-Fi | ![Broken](https://img.shields.io/badge/Broken-red?style=flat-square) | Firmware/driver bring-up required |
| **Connectivity** | Bluetooth | ![Broken](https://img.shields.io/badge/Broken-red?style=flat-square) | Not functional |
| **Graphics** | 3D Acceleration | ![Broken](https://img.shields.io/badge/Broken-red?style=flat-square) | Software rendering only (Mali-400 unsupported) |
| **Multimedia** | Cameras | ![Broken](https://img.shields.io/badge/Broken-red?style=flat-square) | Front and rear sensors non-functional |
| **Power** | Suspend / Sleep | ![Untested](https://img.shields.io/badge/Untested-yellow?style=flat-square) | Deep sleep behavior unverified |
| **Connectivity** | USB OTG | ![Untested](https://img.shields.io/badge/Untested-yellow?style=flat-square) | Host mode unverified |
| **Connectivity** | Cellular / Modem | ![Untested](https://img.shields.io/badge/Untested-yellow?style=flat-square) | Calls, SMS, and mobile data unverified |
| **Sensors** | GPS | ![Untested](https://img.shields.io/badge/Untested-yellow?style=flat-square) | Location services unverified |

---

## UART & Hardware Debugging

For low-level kernel and bootloader debugging, UART pads are exposed on the mainboard:

* **Baud Rate:** `921600`
* **TX:** ![Confirmed](https://img.shields.io/badge/TX-Confirmed-brightgreen?style=flat-square) Outputs logs from the MediaTek preloader, Little Kernel (LK), and Linux userspace.
* **RX:** ![Untested](https://img.shields.io/badge/RX-Untested-yellow?style=flat-square) Serial input has not yet been verified.

---

## Building & Installation

> [!NOTE]
> Because this port is still in early development, it is not yet integrated into upstream build configurations and requires manual repository setup.

1. **Clone the repository** into your local build environment.
2. **Configure the target** for `lenovo-tb-7104i`.
3. **Compile** the kernel and root filesystem image.
4. **Flash** the resulting images to the device using `fastboot` or the MediaTek SP Flash Tool. Ensure you have a full backup of your stock partitions beforehand.

---

## Contributing

Contributions toward resolving the hardware defects listed above—particularly MediaTek Wi-Fi firmware loading and Mali-400 GPU support—are welcome. Please open an issue or submit a pull request with detailed logs and testing notes.
