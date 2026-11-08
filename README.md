# Jirkas-prog

**Home Assistant · Desktop apps · Android · ESP32**

Tools for personal devices, home automation and creative work. Use this directory to find source code, installation instructions and current releases.

[Home Assistant add-ons](https://github.com/Jirkas-prog/home-assistant-addons) · [PC programs](#desktop-and-windows) · [WorkFlow Media](https://github.com/Jirkas-prog/workflow-media) · [Jirka Store](https://github.com/Jirkas-prog/jirka-store)

---

## Home Assistant

The shared repository for add-on installation and updates:

```text
https://github.com/Jirkas-prog/home-assistant-addons
```

Add this address to the repository list in the Home Assistant add-on store. Each application's directory contains its documentation and requirements.

| Project | Get started |
| :--- | :--- |
| **Home Assistant Add-ons** | [Add-on directory and installation](https://github.com/Jirkas-prog/home-assistant-addons#readme) |
| **FastShare Play** | [Current source in the shared repository](https://github.com/Jirkas-prog/home-assistant-addons/tree/main/fastshare_play) |

The standalone `fastshare-play` repository preserves earlier development. New FastShare Play updates are published in the shared repository above.

## Desktop and Windows

[![Download WorkFlow Media for Windows](https://img.shields.io/badge/WorkFlow_Media-DOWNLOAD_FOR_WINDOWS-c4fa67?style=for-the-badge&logo=windows&logoColor=152731)](https://github.com/Jirkas-prog/workflow-media/releases/latest/download/WorkFlow-Media-Windows-x64.exe)

| Project | Purpose | Links |
| :--- | :--- | :--- |
| **WorkFlow Media** | Rust desktop downloader for YouTube, FastShare and other services; media library, browser profiles, English/Czech UI and built-in light/dark themes | [Source and guide](https://github.com/Jirkas-prog/workflow-media) · [Windows EXE](https://github.com/Jirkas-prog/workflow-media/releases/latest/download/WorkFlow-Media-Windows-x64.exe) · [Setup Builder](https://github.com/Jirkas-prog/workflow-media/releases/latest/download/WorkFlow-Media-Setup-Builder-Windows-x64.exe) · [Small update helper](https://github.com/Jirkas-prog/workflow-media/releases/latest/download/WorkFlow-Media-Update-Windows-x64.exe) |
| **Jirka Store** | App store and launcher with a shared application catalog | [Source](https://github.com/Jirkas-prog/jirka-store) · [Releases](https://github.com/Jirkas-prog/jirka-store/releases) |
| **FreeCAD Fusion** | FreeCAD interface with a ribbon, model tree, timeline and CAD tools | [Documentation and compatibility](https://github.com/Jirkas-prog/freecad-fusion#readme) |

## Android

| Project | Purpose |
| :--- | :--- |
| [**ArtCraft**](https://github.com/Jirkas-prog/artcraft_android) | Applications for Android phones and tablets |
| [**FreeCAD Android**](https://github.com/Jirkas-prog/freecad-android) | Experimental offline CAD with WebAssembly and the FusionFlow interface |
| [**Termux Zephyr**](https://github.com/Jirkas-prog/termux-zephyr-android) | An Android project based on Termux |
| [**Jirka Store**](https://github.com/Jirkas-prog/jirka-store) | Android client for the shared application catalog |

## ESP32

Source code, build configuration and tests for individual devices:

| Project | Purpose |
| :--- | :--- |
| [**Z-Lamp**](https://github.com/Jirkas-prog/z-lamp) | Zigbee lights, a Wi-Fi/BLE gateway and an Android client |
| [**IRrem**](https://github.com/Jirkas-prog/irrem) | Infrared remote control, MQTT and Home Assistant |
| [**ESP Termostat**](https://github.com/Jirkas-prog/esp-termostat) | An experimental pair of connected thermostat units |
| [**ESP Termostat Solo**](https://github.com/Jirkas-prog/esp-termostat-solo) | A standalone controller with temperature probes, web UI and MQTT |
| [**ESP Christmas Lights**](https://github.com/Jirkas-prog/esp-christmas-lights) | LED string control, dimming, effects and schedules |
| [**ESP LoRa Chat**](https://github.com/Jirkas-prog/esp-lora-chat) | Local chat and data transfer between two radio nodes |
| [**ESP Desk Buddy**](https://github.com/Jirkas-prog/esp-desk-buddy) | A desktop companion with animated eyes and Home Assistant Assist |

These are source snapshots. Each project's `VALIDATION.md` records the checks performed and their limits. Configure personal settings locally. These imports do not provide new binary releases.

## Linux

**WorkFlow Media** includes a [Linux build guide](https://github.com/Jirkas-prog/workflow-media/blob/main/BUILD-LINUX.md), Rust source and automated Ubuntu build/tests. Linux users compile from source and install the documented desktop and media dependencies; the downloadable EXE files target Windows x64. See the project's [test coverage and desktop limitations](https://github.com/Jirkas-prog/workflow-media/blob/main/TESTING.md).

---

**Before installing:** check the platform, version and requirements in the project's documentation. A source snapshot and a released installation package may represent different stages of development.
