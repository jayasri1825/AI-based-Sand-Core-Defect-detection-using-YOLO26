# AI-based-Sand-Core-Defect-detection-using-YOLO26
YOLO26-based sand core defect detection using computer vision, Roboflow dataset augmentation, and PLC-integrated robotic sorting for automated industrial quality inspection.
# AI-Based Sand Core Defect Detection using YOLO26

## Project Overview

This project focuses on developing an AI-based computer vision system to detect and classify surface defects in industrial sand cores using the YOLO26 object detection model.

Inspired by an industrial problem at Tata Steel Plant, Kharagpur, the system aims to automate sand core inspection and integrate defect detection with robotic pick-and-place operations, reducing manual inspection and preventing defective components from proceeding to further casting processes.

## Problem Statement

In the sand casting process, sand cores may contain defects such as:
- Cracks
- Holes
- Deformation
- Misorientation

The existing robotic system performs pick-and-place operations without identifying defective cores, resulting in defective components being mixed with good-quality ones. Manual inspection is therefore required, increasing inspection time and operational costs.

## Project Objectives

- Develop an AI-based system for automatic sand core defect detection.
- Identify and classify defective and defect-free sand cores.
- Localize defects using bounding boxes.
- Integrate computer vision predictions with PLC-based robotic operations.
- Automate the sorting of good and defective sand cores.

## Technologies Used

| Technology | Application |
|---|---|
| Python | Model implementation |
| YOLO26 | Object detection and defect localization |
| Roboflow | Dataset annotation and augmentation |
| Google Colab | Model training and testing |
| PLC | Industrial robot control integration |
| Computer Vision | Automated quality inspection |

## Dataset Preparation

- Collected 64 images of physical sand core samples from different orientations.
- Organized and annotated images using Roboflow.
- Created four detection classes:
  1. Crack
  2. Deformation
  3. Holes
  4. Good
- Applied image augmentation techniques:
  - Auto-orientation
  - Brightness adjustment
  - Contrast adjustment
  - Rotation
- Expanded the dataset from 64 original images to 516 images.

## Model Development

The YOLO26 object detection model was used to identify defect categories and their locations within input images.

**Implementation steps:**

1. Prepared and annotated the dataset using Roboflow.
2. Applied augmentation techniques to increase dataset diversity.
3. Split the prepared dataset into training and validation sets using an 80:20 or 70:30 ratio.
4. Trained the YOLO26 model using Python in Google Colab.
5. Evaluated the trained model using validation and test datasets.
6. Tested predictions using bounding boxes and confidence scores.

## Model Results

The trained model generates:
- Predicted defect categories.
- Bounding boxes indicating defect locations.
- Confidence scores for individual predictions.

**Observed prediction confidence scores: approximately 97–99%.**


## Robot Integration and Automation

The trained computer vision model was connected to the industrial robot indicator system.

The PLC was configured as the master controller and the robot as the slave.

**Working Process:**

1. Sand core images are processed by the trained YOLO26 model.
2. The model identifies whether a sand core is good or defective.
3. Classification results are communicated to the robot indicator system.
4. The robot selectively picks defect-free sand cores and places them on conveyor belts.
5. Defective sand cores are separated for rejection.

This connects AI-based visual inspection with physical robotic pick-and-place operations.

## Workflow

Image Collection → Dataset Annotation → Image Augmentation → YOLO26 Training → Defect Detection → PLC Communication → Robotic Sorting

## Key Outcomes

- Automated detection of sand core surface defects.
- Classification into four categories.
- Defect localization using bounding boxes.
- Integration of AI-based inspection with robotic sorting.
- Reduced dependence on manual inspection.
- Improved identification of defective components before further casting operations.

## Project Learnings

- Practical implementation of computer vision for industrial quality inspection.
- Dataset annotation and augmentation using Roboflow.
- YOLO-based object detection and localization.
- Model training and testing using Python and Google Colab.
- Understanding PLC-based industrial automation.
- Integration of AI predictions with robotic operations.

## Future Scope

- Expand the dataset with more physical sand core samples.
- Improve model generalization across different lighting conditions and orientations.
- Evaluate performance using precision, recall, F1-score and mAP.
- Explore real-time camera-based defect detection.
- Further improve integration between the vision system and industrial robotic operations.

---

**Project Domain:** Computer Vision | Artificial Intelligence | Industrial Automation | Robotics

**Model:** YOLO26

**Dataset Tool:** Roboflow

**Implementation:** Python | Google Colab
