# Image Object Detection using YOLOv8

## Overview

This project performs object detection on multiple images using the YOLOv8 deep learning model. It identifies objects, draws bounding boxes, displays confidence scores, and saves the processed images.

## Features

- Detect objects in multiple images
- Draw bounding boxes
- Display object names
- Show confidence scores
- Count detected objects
- Save detected images

## Technologies Used

- Python
- YOLOv8
- Ultralytics
- Pillow
- Matplotlib

## Project Structure

```
Image-Object-Detection-YOLOv8/
│
├── images/
├── outputs/
├── Image_Object_Detection.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation

```bash
pip install -r requirements.txt
```

## How to Run

1. Open `Image_Object_Detection.ipynb` in Jupyter Notebook.
2. Run all cells.
3. The detected images will be saved in the `outputs` folder.

## Sample Output

- Person
- Car
- Dog
- Cat

Each detected object is displayed with a bounding box, confidence score, and object count.

## Author

Alishah Ashraf