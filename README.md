# TerminalVision AI

## Overview
A computer vision pipeline architected to monitor automated terminal equipment using **PyTorch**, **TensorFlow**, and **OpenCV**. It achieves 95% accuracy in object detection and anomaly classification, supporting real-time operational decision-making.

## Features
- **Object Detection**: Identifies containers, cranes, and vehicles in real-time.
- **Anomaly Classification**: Detects equipment malfunctions or safety violations.
- **Fast Processing**: Deployed via containerized APIs with sub-100ms latency.
- **Dataset Automation**: Automated ingestion of video/image datasets.

## Tech Stack
- **Frameworks**: PyTorch, OpenCV, TensorFlow
- **Task**: Object Detection, Classification
- **Deployment**: Docker/API

## Usage
### Run Pipeline
```bash
python src/vision_pipeline.py --source feed.mp4
```
