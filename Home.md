# Repeater

Welcome to the Repeater DATV project! This repository hosts the source code for a fully software derived DATV (Digital Amateur TeleVision ) Repeater using the GO Programming language with the GStreamer Framework. The software is used exclusively for the GARC (Geelong Amateur Radio Club) VK3RGL's DATV repeater located at their Mt Anakie site. 

## Features
- Runs completely as a service, No GUI.. There are reasons why no GUI.
- Multiple channels
- Code base adaptable to add other features.
- All H.264 decoding and encoding using GPU. (Must have Nvidia or other GPU hardware available)
- AV mixer entirely in GStreamer pipelines 
- RTMP streamer to BATC site.

## Installation

To get started with repeater, clone this repository and follow the instructions below:

```bash
git clone https://github.com/TVforME/repeater.git
cd repeater
# Add installation commands here

