# Weed Detection and Target Killing System (WEEDBOT AI)

Final-year AI & Data Science engineering project developed at **SNJB's Late Sau. Kantabai Bhavarlalji Jain College of Engineering, Chandwad** (2025–26), building an intelligent precision-agriculture rover that detects weeds in agricultural fields using computer vision and deep learning, supports remote monitoring and rover control via the **WEEDBOT AI** HUD, and executes targeted weed elimination.

## Detailed Project Overview
- **Problem & Motivation:** Manual weeding is labor-intensive and costly, while blanket herbicide spraying increases expenses and harms crops, soil, and the environment. **WEEDBOT AI** addresses this by detecting weeds, locating targets, and supporting selective removal.
- **Computer Vision & Deep Learning (`mobile_net.py`, `yolo v8.ipynb`, `Yolo v8 output.pdf`):**
  - **MobileNetV2 Classifier (`mobile_net.py`):** Built using TensorFlow/Keras `MobileNetV2` (ImageNet weights, `224x224` input size, `ImageDataGenerator` augmentation, Adam optimizer, binary cross-entropy loss over 50 epochs) with confidence thresholding to classify weed vs. non-weed/crop imagery and save trained weights (`.h5`).
  - **YOLOv8 Object Detection & Output Report (`yolo v8.ipynb` & `Yolo v8 output.pdf`):** Object detection workflow for real-time weed identification paired with an exported PDF output summarizing detection runs and results.
- **Hardware & Electrical Architecture (`Schematic_Dig_Hardware -3.pdf`):**
  - Pairs a **Raspberry Pi 5** for vision and inference with an **ATmega2560 (Arduino Mega)** microcontroller over USB-UART/serial for low-level rover movement and actuator control.
  - Powered from a **12V battery** via **OSKJ 300W step-down** buck converters, driving 12V DC motors through dual **BTS7960** motor drivers and servos (**MG995** / **SG90**) via a **PCA9685** 16-channel PWM servo driver, alongside camera and **HC-05** Bluetooth integration.
- **WEEDBOT AI Rover HUD (`AppImg1.jpeg`, `AppImg2.jpeg`, `AppImg3.jpeg`):**
  - Provides live **ROVER HUD** states (`TARGET LOCKED`, `SENSORS ACTIVE`, `ANALYZING TERRAIN`, response time in ms, and timer), weed confidence bounding boxes (`WEED` detections and scores), directional **DRIVE** controls, and **ACTION** triggers.

## Visual Previews

### App Interface & Weed HUD Detections
![WEEDBOT AI HUD - Target Locked](AppImg1.jpeg)
![WEEDBOT AI HUD - Sensors Active](AppImg2.jpeg)
![WEEDBOT AI HUD - Analyzing Terrain](AppImg3.jpeg)

### Field Weed Sample & Hardware Schematic
![Field Weed Sample](img%20(464).jpeg)
![Field Weed Sample](img%20(465).jpeg)
![Field Weed Sample](img%20(466).jpeg)
- **Hardware Schematic Diagram:** [Schematic_Dig_Hardware -3.pdf](Schematic%20Dig%20Hardware%20-3.pdf) *(upload a `.png` screenshot of the schematic if you want it displayed inline as an image)*

## Repository Files
- **App Interface:** `AppImg1.jpeg`, `AppImg2.jpeg`, `AppImg3.jpeg`
- **Model Code:** `mobile_net.py`, `yolo v8.ipynb`
- **Outputs & Schematics:** `Yolo v8 output.pdf`, `Schematic_Dig_Hardware -3.pdf`
- **Dataset Samples:** `img (464).jpeg`, `img (465).jpeg`, `img (466).jpeg`, `img (467).jpeg`, `img (481).jpeg`

## Validation, Competition & Publication
- **System Testing:** Verified across functional test cases (`TC01`–`TC10`) covering camera capture, weed detection and localization, rover navigation, Wi-Fi monitoring, elimination, database logging, and continuous operation.
- **Competition:** Presented at **Synergy-2026** (26 April 2026, Project ID: `PID_046`).
- **Journal Publication:** *"Design And Implementation of An Embedded CNN based Weed Detection and Mechanical Weed Elimination Rover"*, **IJARCCE**, Vol. 15, Issue 5, May 2026, DOI: `10.17148/IJARCCE.2026.155268`.
