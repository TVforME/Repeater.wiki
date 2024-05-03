# DATV Repeater

Welcome to the **DATV Repeater** project! This repository hosts the source code for a software-derived Digital Amateur Television (DATV) Repeater.

The concept of this repeater was developed during the COVID-19 lockdowns, inspired by the [Voctomix](https://github.com/voc/voctomix) project. Our implementation primarily borrows ideas from Voctomix but leverages the concurrency and parallelism capabilities of Go's goroutines for enhanced performance. This software is exclusively used by the Geelong Amateur Radio Club (GARC) for the club's DATV repeater VK3RGL, located at their Mt Anakie repeater site, 15 km from Geelong. [Learn more about GARC](https://www.vk3atl.org).

## Features

- **Service-Only Operation:** The repeater runs entirely as a service without a GUI, which simplifies its deployment and operation.
- **Multi-Channel Support:** Configurable to support multiple broadcasting channels.
- **Hardware Requirements:** Utilizes TBS6522 Quad receiver for RX and UT-100C USB or Decktec DTA-2116 USB/PCIe cards for TX.
- **Video Processing:** Implements H.264 decoding and encoding with GPU acceleration (requires Nvidia or compatible GPU).
- **Audio and Video Mixing:** Uses GStreamer pipelines for all AV mixing tasks.
- **Streaming:** Includes an RTMP streamer to broadcast to the BATC site.
- **Additional Features:** Internal test chart generator, overlays with DSK for HTML5-based lower thirds, full datetime scheduling, DTMF remote control via UHF side channel, and a modular design that allows for the addition of new features.

## Installation

Ensure all required hardware is installed and drivers are configured. For driver installation and setup, refer to the configuration section below.

## Dependencies

- GStreamer > 1.24.0
- nvcodec for Nvidia GPU acceleration

To get started with the DATV Repeater, clone this repository and follow the setup instructions:

```bash
git clone https://github.com/TVforME/Repeater.git
cd Repeater
chmod +x install.sh
./install.sh
