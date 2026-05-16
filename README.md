# YOLOv8 Crowd Detection and Counting

## Overview
This project implements crowd detection and counting using the YOLOv8 object detection model.

The system detects people in uploaded images and estimates crowd size using computer vision techniques.

---

## Features
- Person detection using YOLOv8
- Crowd counting
- Bounding box visualization
- Confidence filtering
- Result visualization

---

## Tech Stack
- Python
- YOLOv8
- OpenCV
- Matplotlib
- NumPy

---

## Project Structure

```text
yolov8-crowd-detection/
│
├── notebooks/
│   └── count_YOLOv8.ipynb
│
├── outputs/
├── images/
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Installation

```bash
pip install -r requirements.txt
```

---

## Run Project

Open the notebook and execute all cells.

```bash
jupyter notebook
```

---

## Model Used

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
```

---

## Future Improvements
- Video crowd detection
- Live webcam integration
- Real-time analytics
- Crowd density estimation

---

## Author
Bhavana  
AI Engineer | Deep Learning | Computer Vision