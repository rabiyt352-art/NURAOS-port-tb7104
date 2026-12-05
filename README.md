# NuraOS Port & Prebuilt ROM: Lenovo Tab E7 (`lenovo-tb-7104i`)

[![Status](https://img.shields.io/badge/Status-Experimental%20%2F%20WIP-red?style=for-the-badge)](https://wiki.nura.eco)
[![Model](https://img.shields.io/badge/Model-TB--7104I%20(3G%2BWiFi)-orange?style=for-the-badge)]()
[![Kernel](https://img.shields.io/badge/Kernel-Linux%203.18.79-blue?style=for-the-badge)](https://www.kernel.org/)
[![Architecture](https://img.shields.io/badge/Arch-armv7-lightgrey?style=for-the-badge)]()
[![Release](https://img.shields.io/badge/Build-Prebuilt%20ROM%20Included-success?style=for-the-badge)]()

> [!CAUTION]
> **Hardware Variant Compatibility Warning (`TB-7104I` ONLY)**  
> This port and the included prebuilt ROM are strictly for the **3G + Wi-Fi (`TB-7104I`)** variant of the Lenovo Tab E7 (powered by the MediaTek MT8321).  
> **DO NOT** flash these images onto the **Wi-Fi only (`TB-7104F`)** model (which uses the MediaTek MT8167 SoC). Flashing across mismatched chipsets will result in a hard brick.

> [!WARNING]
> **Early Development / Experimental Build**  
> Core connectivity and graphics features—including Wi-Fi, Bluetooth, and 3D acceleration—are currently broken. This repository provides both device bring-up sources and a prebuilt image for developers and testers, **not** for daily use.

---

## Repository Contents

This repository includes both the device configuration sources and pre-compiled system/boot binaries for immediate testing:

* `boot.img` — Prebuilt downstream Linux `3.18.79` kernel and NuraOS initramfs.
* `rootfs.img` / `system.img` — Fully compiled NuraOS root filesystem image targeted for `lenovo-tb-7104i`.
* `device/` & `kernel/` — Device tree, kernel configuration, and build scripts for compiling from source.

---

## Hardware Specifications (`TB-7104I`)

| Component | Specification | Notes |
| :--- | :--- | :--- |
| **Manufacturer** | Lenovo | — |
| **Marketing Name** | Tab E7 / Tab 7 Essential | — |
| **Exact Model** | `TB-7104I` | **3G + Wi-Fi SKU only** (Incompatible with `TB-7104F`) |
| **Codename** | `lenovo-tb-7104i` | — |
| **SoC** | MediaTek MT8321 | 28nm Quad-Core SoC |
| **CPU** | 4× 1.3 GHz ARM Cortex-A7 | `armv7l` architecture |
| **GPU** | ARM Mali-400 MP2 | Currently unaccelerated (software rendering) |
| **RAM / Storage** | 1 GB LPDDR3 / 8 GB or 16 GB eMMC | Expandable via microSD |
| **Display** | 7.0" TN TFT LCD (`1024 × 600`) | ~170 PPI |
| **Kernel** | Linux `3.18.79` | Downstream MediaTek Android kernel base |

---

## Feature & Defect Matrix

Status data below reflects current hardware bring-up results documented on the [Nura Wiki](https://wiki.nura.eco).

| Subsystem | Feature | Status | Technical Notes & Known Defects |
| :--- | :--- | :--- | :--- |
| **Display** | Framebuffer / Panel | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Console and framebuffer output initialize reliably |
| **Input** | Touchscreen | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Capacitive touch coordinates register accurately |
| **Input** | Hardware Keys | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Power, Volume Up, and Volume Down functional |
| **Networking** | USB Gadget (RNDIS/ECM) | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | SSH and Telnet accessible via USB in both initramfs and rootfs |
| **Storage** | Internal eMMC | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Partition mounting and read/write operations functional |
| **Storage** | MicroSD Slot | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | External storage detection and mounting functional |
| **Audio** | ALSA / Audio Routing | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Internal speaker, microphone, and 3.5mm headset jack work |
| **Sensors** | Accelerometer | ![Working](https://img.shields.io/badge/Working-brightgreen?style=flat-square) | Orientation events reported properly |
| **Networking** | Wi-Fi | ![Broken](https://img.shields.io/badge/Broken-red?style=flat-square) | MediaTek combo-chip firmware loading / WMT initialization fails |
| **Networking** | Bluetooth | ![Broken](https://img.shields.io/badge/Broken-red?style=flat-square) | Dependent on MediaTek WMT/combo-chip bring-up |
| **Graphics** | 3D Acceleration | ![Broken](https://img.shields.io/badge/Broken-red?style=flat-square) | No Mesa/Lima driver support on downstream 3.18; llvmpipe/CPU rendering only |
| **Multimedia** | Cameras (Front & Rear) | ![Broken](https://img.shields.io/badge/Broken-red?style=flat-square) | MediaTek proprietary camera ISP/sensor drivers unimplemented |
| **Power** | Suspend / Deep Sleep | ![Untested](https://img.shields.io/badge/Untested-yellow?style=flat-square) | S3/suspend-to-RAM entry and wake behavior unverified |
| **USB** | USB OTG (Host Mode) | ![Untested](https://img.shields.io/badge/Untested-yellow?style=flat-square) | External USB peripheral power and enumeration unverified |
| **Cellular** | 3G Modem / RIL | ![Untested](https://img.shields.io/badge/Untested-yellow?style=flat-square) | Voice calls, SMS, and cellular data unverified |
| **Sensors** | GPS | ![Untested](https://img.shields.io/badge/Untested-yellow?style=flat-square) | GNSS/GPS positioning unverified |

---

## Flashing the Prebuilt ROM

### Prerequisites
* A **Lenovo Tab E7 (`TB-7104I`)** with an unlocked bootloader.
* `adb` and `fastboot` installed on your host machine (or **MediaTek SP Flash Tool** with the MT8321 scatter file).
* A full backup of your stock `boot`, `system`, `userdata`, and `nvram` partitions. **Do not erase `nvram`**, or you will lose your IMEI and baseband calibration.

### Option A: Flashing via Fastboot
1. Boot the tablet into Fastboot mode (`Power + Volume Down` while powered off, or run `adb reboot bootloader`).
2. Verify device detection and confirm the product identifier matches `TB-7104I`:
   ```bash
   fastboot devices
   fastboot getvar product
