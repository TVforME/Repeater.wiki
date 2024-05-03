# Repeater

Welcome to my **DATV Repeater** project! This repository hosts the source code for my software derived DATV (**D**igital **A**mateur **T**ele**V**ision ) Repeater.
Repeater was an inspiration from the [voctomix](https://github.com/voc/voctomix) project using the GStreamer Framework using Python. The repeater uses a majority of ideas behind voctomix however, leverages GO's goroutines and parallelism. The software is used exclusively by the GARC (Geelong Amateur Radio Club) for the Club's DATV repeater VK3RGL located at their Mt Anakie repeater site 15kms from the Geelong [Geelong Amateur Radio Club](https://www.vk3atl.org)

## Features
- Runs completely as a service, No GUI.. There are reasons why no GUI.
- Configurable to support more than one channel.
- RX Hardware- TBS6522 Quad receiver
- TX hardware- USB UT-100C or Decktec DTA-2116 USB/PCIe cards
- H.264 decoding and encoding using GPU. (Must have Nvidia or other GPU hardware available)
- AV mixer entirely in GStreamer pipelines 
- RTMP streamer to BATC site.
- Internal Test Chart Generator
- Overlays with DSK (Down Stream Keyer to use WPE html5 based lower thirds etc)
- Full Date time scheduling regime.
- DTMF remote control via UHF side channel.
- Ability to adopt other features, software modular in design.

## Installation

Make sure all hardware is installed with drivers.
<see configuration section for building drivers>

## Dependencies Required

GStreamer > 1.24.0

nvcodec installed.

To get started with repeater, clone this repository and follow the instructions below:

```bash
git clone https://github.com/TVforME/Repeater.git
cd Repeater
# Add installation commands here
chmod +x install.sh
./install.sh

