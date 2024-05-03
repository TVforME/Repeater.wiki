# DATV Repeater

Welcome to the **DATV Repeater** project! This repository hosts the source code for a software-derived Digital Amateur Television (DATV) Repeater.

The concept of this repeater was developed during the COVID-19 lockdowns, inspired by the [Voctomix](https://github.com/voc/voctomix) project. Our implementation primarily borrows ideas from Voctomix but leverages the concurrency and parallelism capabilities of Go's parallelism for enhanced performance. This software is exclusively used by the Geelong Amateur Radio Club (GARC) for the club's DATV repeater VK3RGL, located at their Mt Anakie repeater site, 30 km Northwest from the Geelong townhall. [Learn more about GARC](https://www.vk3atl.org).

## Features

- **Service-Only Operation:** The repeater runs entirely as a service without a GUI, which simplifies its deployment and operation. The server uses a BMC for remote ssh management.
- **Multi-Channel Support:** Configurable to support multiple broadcasting channels.
- **Hardware Requirements:** Utilises TBS6522 TBS-Technologies Quad receiver for RX and UT-100C USB or Decktec DTA-2116 USB/PCIe cards for TX.
- **Local Monitoring:** Blackmagic Decklink Duo PCIe card for local in-Rack monitoring over SDI connections.
- **Video Processing:** Implements H.264 decoding and encoding with GPU acceleration (requires Nvidia or compatible GPU).
- **Audio and Video Mixing:** Uses GStreamer pipelines for all AV mixing tasks leveraging GPU where possible.
- **Streaming:** Includes an RTMP streamer to broadcast to the BATC site via our 5.8GHz highspeed RF link.
- **Additional Features:** Internal test chart generator, overlays with DSK for HTML5-based lower thirds, full datetime scheduling, DTMF remote control via UHF side channel, and a modular design that allows for the addition of new features.

## Requirements

- [Repeater Server Hardware](https://github.com/TVforME/Repeater/wiki/repeater-server%E2%80%90hardware)
- Ubuntu 24.04 LTS (desktop/server)
- [GStreamer > 1.24.0](https://gitlab.freedesktop.org/gstreamer/)
- nvh264enc and nvh264dec for Nvidia GPU acceleration

## Dependencies

Ensure all required hardware is installed and drivers are configured. For driver installation and setup, refer to the configuration section below.
The install.sh script checks dependencies and for needed hardware and loads of builds these on the system.

There are multitude of dependencies to run repeater.
Each have their own How-to.

TBS 6522 drivers.
Dektec DTA PCIe drivers.
Blackmagic Duo2 drivers.

Latest GStreamer build with x264 and nvcodes.

External app dependencies:-
- TSduck
- mptsd
- vbit2

## Installation
To get started with the DATV Repeater, clone this repository and follow the setup instructions:

```bash
git clone https://github.com/TVforME/Repeater.git
cd Repeater
chmod +x install.sh
./install.sh

./repeater <options>
