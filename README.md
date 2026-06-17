# Smart Doorbell

A low-cost, open-source wireless video doorbell built around an ESP32-S3 bell unit and a Raspberry Pi indoor interface.

The intended system will provide live video, visitor audio, an indoor chime, and browser-based push-to-talk communication over a local network.

> This project is currently in the initial development and documentation phase. The features described under **Planned functionality** have not yet been implemented.

## Project status

| Area | Status |
|---|---|
| Repository and documentation structure | In progress |
| Raspberry Pi development environment | Not started |
| ESP32 development environment | Not started |
| Doorbell control communication | Not started |
| Indoor chime | Not started |
| Live video | Not started |
| Visitor audio | Not started |
| Push-to-talk return audio | Not started |
| Deep-sleep operation | Not started |
| Recording and cloud upload | Planned for a later version |

## Problem being solved

Commercial smart doorbells can be expensive, dependent on proprietary cloud platforms, and difficult to modify.

This project explores whether a practical wireless video doorbell can be built using accessible hardware and local-network communication.

## Planned version-one functionality

The first usable version is intended to support:

- A battery-powered outdoor ESP32-S3 module
- Physical button wake-up
- Wi-Fi connection after wake-up
- Doorbell notification to a Raspberry Pi
- An audible indoor chime
- Live video in a local browser interface
- Live visitor audio
- Half-duplex push-to-talk audio
- Manual and automatic session termination
- Return to deep sleep after the session

Video recording and cloud upload are deliberately deferred until reliable live communication has been demonstrated.

## High-level architecture

The system has two main parts:

### Outdoor module

Planned components include:

- Seeed Studio XIAO ESP32-S3 Sense
- Camera
- Microphone
- External speaker
- MAX98357A I2S amplifier
- Physical doorbell button
- LiPo battery
- Charging circuitry

The outdoor module will remain in deep sleep while inactive and wake when the doorbell button is pressed.

### Indoor hub

The indoor hub will use a Raspberry Pi 3 to provide:

- Doorbell event coordination
- Indoor chime control
- A local web application
- Communication between the browser and outdoor unit
- Future session recording and upload control

## Repository structure

```text
smart-doorbell/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── development-log/
├── outdoor-firmware/
├── indoor-hub/
│   ├── backend/
│   ├── frontend/
├── hardware/