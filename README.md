# Weed Detection and Target Killing System (WEEDBOT AI)

Final-year AI & Data Science engineering project developed, building an intelligent precision-agriculture rover that detects weeds in agricultural fields using computer vision and deep learning, supports remote monitoring and rover control via the **WEEDBOT AI** HUD, and executes targeted weed elimination.

## Detailed Project Overview
- **Problem & Motivation:** Manual weeding is labor-intensive and costly, while blanket herbicide spraying increases expenses and harms crops, soil, and the environment. **WEEDBOT AI** addresses this by detecting weeds, locating targets, and supporting selective removal.
- **Computer Vision & Deep Learning (`02_model_code/` & `03_yolo_outputs/`):**
  - **MobileNetV2 Classifier (`mobile_net.py`):** Built using TensorFlow/Keras `MobileNetV2` (ImageNet weights, `224x224` input size, `ImageDataGenerator` augmentation, Adam optimizer, binary cross-entropy loss over 50 epochs) with confidence thresholding to classify weed vs. non-weed/crop imagery and save trained weights (`.h5`).
  - **YOLO Object Detection & Output Report:** Object detection workflow for real-time weed identification paired with an exported PDF output summarizing detection runs and results.
- **Hardware & Electrical Architecture (`04_hardware_schematic/`):**
  - Pairs a **Raspberry Pi 5** for vision and inference with an **ATmega2560 (Arduino Mega)** microcontroller over USB-UART/serial for low-level rover movement and actuator control.
  - Powered from a **12V battery** via **OSKJ 300W step-down** buck converters, driving 12V DC motors through dual **BTS7960** motor drivers and servos (**MG995** / **SG90**) via a **PCA9685** 16-channel PWM servo driver, alongside camera and **HC-05** Bluetooth integration.
- **WEEDBOT AI Rover HUD (`05_app_interface/`):**
  - Provides live **ROVER HUD** states (`TARGET LOCKED`, `SENSORS ACTIVE`, `ANALYZING TERRAIN`, response time in ms, and timer), weed confidence bounding boxes (`WEED` detections and scores), directional **DRIVE** controls, and **ACTION** triggers.

## Visual Previews

### App Interface & Weed HUD Detections
![WEEDBOT AI HUD - Target Locked](05_app_interface/AppImg1.jpeg)
![WEEDBOT AI HUD - Sensors Active](05_app_interface/AppImg2.jpeg)
![WEEDBOT AI HUD - Analyzing Terrain](05_app_interface/AppImg3.jpeg)

### Field Weed Sample & Hardware Schematic
![Field Weed Sample](01_dataset_samples/img%20(464).jpg)
![Field Weed Sample](01_dataset_samples/img%20(465).jpg)
![Field Weed Sample](01_dataset_samples/img%20(466).jpg)
![Field Weed Sample](01_dataset_samples/img%20(467).jpg)
![Field Weed Sample](01_dataset_samples/img%20(481).jpg)
![Hardware Schematic](04_hardware_schematic/hardware_schematic.png)

## Repository Structure
- `01_dataset_samples/` – Sample field weed images (`img (464).jpg`–`img (481).jpg`)
- `02_model_code/` – YOLO and MobileNet (`mobile_net.py`) training and inference code
- `03_yolo_outputs/` – Exported YOLO output PDF and result files
- `04_hardware_schematic/` – Hardware schematic (`Schematic_Dig_Hardware -3.pdf` and PNG preview)
- `05_app_interface/` – `WEEDBOT AI` HUD screenshots (`AppImg1.jpeg`–`AppImg3.jpeg`)

## Validation, Competition & Publication
- **System Testing:** Verified across functional test cases (`TC01`–`TC10`) covering camera capture, weed detection and localization, rover navigation, Wi-Fi monitoring, elimination, database logging, and continuous operation.
- **Journal Publication:** *"Design And Implementation of An Embedded CNN based Weed Detection and Mechanical Weed Elimination Rover"*, **IJARCCE**, Vol. 15, Issue 5, May 2026, DOI: `10.17148/IJARCCE.2026.155268`.
```[cite: 10, 11, 20, 21, 29, 30, 35, 37, 64, 65, 82, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96]
