# Repeater

Welcome to my **DATV Repeater** project! This repository hosts the source code for a fully software derived DATV (**D**igital **A**mateur **T**ele**V**ision ) Repeater using the GStreamer Framework wrapped in GO. The software is used exclusively by the GARC (Geelong Amateur Radio Club) VK3RGL's DATV repeater located at their Mt Anakie site. [Geelong Amateur Radio Club](https://www.vk3atl.org)

## Features
- Runs completely as a service, No GUI.. There are reasons why no GUI.
- Configure more than one channel.
- TBS6522 Quad receiver
- USB UT-100C or Decktec DTA-2116 for DVB-T/T2 output
- Ability to include other features, software modular in design.
- H.264 decoding and encoding using GPU. (Must have Nvidia or other GPU hardware available)
- AV mixer entirely in GStreamer pipelines 
- RTMP streamer to BATC site.
- Internal Test Chart Generator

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

