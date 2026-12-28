# VisionVoice — Adaptive Audio Scene Understanding

## Overview

VisionVoice is a Python-based computer vision prototype
exploring spoken scene descriptions for blind and low-vision
users. It combines pretrained object detection, spatial
analysis and text-to-speech.

## Features

- Object detection using pretrained YOLOv8n
- Confidence-based detection filtering
- Horizontal spatial classification
- Brief and detailed description modes
- Spoken feedback using Google Text-to-Speech
- Interactive Google Colab implementation

## Architecture

Input Image
→ YOLOv8 Object Detection
→ Spatial Classification
→ Adaptive Description Generation
→ Text-to-Speech

## Technologies

- Python
- YOLOv8 (Ultralytics)
- OpenCV
- gTTS
- Google Colab

## Demonstration

The prototype was tested on a sample street image.
It detected a bus and multiple people and generated
both brief and spatially detailed audio descriptions.

## How to Run

1. Open VisionVoice.ipynb in Google Colab.
2. Run the cells sequentially.
3. Use the provided sample image or upload a photograph.
4. Play the generated audio descriptions.

## Limitations

- Operates on static images, not live video.
- Horizontal positions are approximate.
- Detection accuracy depends on image quality.
- No depth estimation or obstacle distance calculation.
- Not validated with blind or low-vision users.
- Not intended for real-world navigation or safety decisions.

## Future Work

- Real-time video processing
- User-selectable feedback preferences
- Additional spatial information
- Accessibility evaluation with users
- Integration research for assistive devices
