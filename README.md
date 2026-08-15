# 🚗 Road Traffic Vehicle Tracking using CVAT

## 📌 Project Overview

This project demonstrates manual **road traffic vehicle tracking and video annotation** using CVAT (Computer Vision Annotation Tool).

Vehicles were annotated across video frames using bounding boxes and track objects. The project demonstrates object tracking, frame-by-frame annotation, object identity management, and preparation of annotation data for computer vision applications.

## 🛠 Annotation Tool

- CVAT (Computer Vision Annotation Tool)

## 🎯 Annotation Type

- Video Object Tracking
- Bounding Box Annotation
- Track-based Annotation
- Multi-object Tracking

## 🏷️ Classes

- Car
- Train

## 📂 Annotation Formats

The project includes annotations exported in:

- CVAT for Video 1.1
- MOT (Multiple Object Tracking) format

Important annotation files are stored in the `annotations/` folder:

- `annotations.xml` — CVAT video tracking annotations
- `gt.txt` — MOT tracking annotation data
- `labels.txt` — class/label information

## 🖼️ Annotation Samples

### Sample 1
![Vehicle Tracking Sample 1](annotations/samples/vehicle_tracking_01.png)

### Sample 2
![Vehicle Tracking Sample 2](annotations/samples/vehicle_tracking_02.png)

### Sample 3
![Vehicle Tracking Sample 3](annotations/samples/vehicle_tracking_03.png)

### Sample 4
![Vehicle Tracking Sample 4](annotations/samples/vehicle_tracking_04.png)

## 🔄 Annotation Workflow

1. Imported road traffic video into CVAT.
2. Created vehicle labels/classes.
3. Applied bounding boxes around visible vehicles.
4. Used track objects to maintain vehicle identity across frames.
5. Adjusted bounding boxes as vehicle position and size changed.
6. Marked objects appropriately when they left the visible scene.
7. Reviewed annotations for bounding-box accuracy and tracking consistency.
8. Exported annotations in CVAT and MOT formats.
9. Organized annotation files and visual samples for GitHub documentation.

## 🧠 Skills Demonstrated

- Data Annotation
- Video Annotation
- Object Tracking
- Multi-Object Tracking
- Bounding Box Annotation
- CVAT
- Computer Vision Dataset Preparation
- Annotation Quality Control
- MOT Dataset Format
- Tracking Data Management

## 📁 Repository Structure

road-traffic-vehicle-tracking/
├── annotations/
│   ├── annotations.xml
│   ├── gt.txt
│   └── labels.txt
├── samples/
│   ├── vehicle_tracking_01.png
│   ├── vehicle_tracking_02.png
│   ├── vehicle_tracking_03.png
│   └── vehicle_tracking_04.png
└── README.md

## 🎯 Project Purpose

The purpose of this project is to demonstrate practical experience in preparing annotated video datasets for computer vision and multi-object tracking applications.

This project is part of my data annotation and computer vision portfolio.
