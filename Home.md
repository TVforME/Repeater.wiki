# Repeater

Welcome to my DATV Repeater project! This repository hosts the source code for a fully software derived DATV (Digital Amateur TeleVision ) Repeater using the GStreamer Framework wrapped in GO. The software is used exclusively by the GARC (Geelong Amateur Radio Club) VK3RGL's DATV repeater located at their Mt Anakie site. 

## Features
- Runs completely as a service, No GUI.. There are reasons why no GUI.
- Configure more than one channel.
- Ability to include other features, software modular in design.
- H.264 decoding and encoding using GPU. (Must have Nvidia or other GPU hardware available)
- AV mixer entirely in GStreamer pipelines 
- RTMP streamer to BATC site.
- Internal Test Chart Generator

## Installation

To get started with repeater, clone this repository and follow the instructions below:

```bash
git clone https://github.com/TVforME/Repeater.git
cd Repeater
# Add installation commands here
chmod +x install.sh
./install.sh

