# Wrestling Radar: Kinematic Pose Tracking (Demo Build)

![Python Version](https://img.shields.io/badge/python-3.8%2B-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.8.0-green.svg)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10.0-orange.svg)
![License](https://img.shields.io/badge/license-Proprietary-red.svg)

## Abstract
This repository contains a lightweight, open-source demonstration of the Wrestling Radar architecture. The system leverages RGB camera feeds to perform real-time, markerless biomechanical tracking and posture extraction using deep learning inference models (Google MediaPipe) and OpenCV.

This specific build validates fundamental pipeline execution, focusing on basic lower-limb angle calculation (Trigonometric Kinematics) via spatial coordinate extraction.

## Installation Protocol
To deploy this demonstration locally, clone the repository and initialize the required dependencies:

```bash
git clone [https://github.com/urands1/Wrestling-Radar-Demo.git](https://github.com/urands1/Wrestling-Radar-Demo.git)
cd Wrestling-Radar-Demo
pip install -r requirements.txt

Execution
​Initialize the tracker via the main Python execution script:
python src/tracker_demo.py
Note: Press the 'q' key to terminate the local video feed and close the environment.
​Intellectual Property & Commercial Disclaimer
​The source code provided in this repository serves strictly as a foundational technical demonstration.
​The advanced proprietary algorithms of the full enterprise system, including:
​Dynamic Center of Mass (CoM) triangulation
​Base of Support (BoS) violation matrices
​Severe occlusion (limb overlap) interpolation models
​Gyroscopic sensor fusion for camera angle normalization
​are explicitly excluded from this repository and remain closed-source intellectual property.
​For B2B integration inquiries, Med-Tech deployment, or commercial licensing of the full kinematic engine, please contact the lead architect:
Email: ramazanylmaz96@gmail.com
