# NAJEED | AI-Powered Emergency Response Drone

An AI-assisted search and rescue drone prototype combining computer vision, human pose estimation, wound segmentation, real-time video analysis, and casualty monitoring.

---

[Live dashboard](https://nuhaaedh15.github.io/NAJEED-Drone-AI/NAJEED-Dashboard/dashboard.html) · [Project source](#project-structure) · [My contribution](#my-contribution) · [Setup](#installation-and-setup)

> Educational prototype. The browser dashboard uses prerecorded footage and simulated patient data, GPS coordinates, and mission controls; it does not connect to a physical drone or provide medical assessments.

## Project Overview

NAJEED was developed to explore how artificial intelligence and unmanned aerial vehicles (UAVs) can support emergency response and search and rescue operations.

Using the RoboMaster TT / DJI Tello drone, the system analyzes live camera footage to detect individuals, monitor body movement, identify visible wounds, and localize potentially injured body areas.

The project combines AI models, drone control, and a monitoring dashboard to support preliminary casualty assessment.

## Live Interactive Dashboard

[**Launch NAJEED Dashboard**](https://nuhaaedh15.github.io/NAJEED-Drone-AI/NAJEED-Dashboard/dashboard.html)

Explore the interactive emergency response dashboard featuring prerecorded AI detection footage, simulated patient assessments, GPS information, and mission controls.

**No installation required.**

---
## Project Demonstration

Explore the recorded drone footage and interactive dashboard to see the prototype's pose estimation, wound detection, and casualty monitoring workflow.

- [Open the interactive dashboard](https://nuhaaedh15.github.io/NAJEED-Drone-AI/NAJEED-Dashboard/dashboard.html) and select **Start Mission** to play the embedded demo footage.
- [Watch the recorded drone demonstration (browser-compatible MP4)](https://nuhaaedh15.github.io/NAJEED-Drone-AI/NAJEED-Dashboard/demo-video.html).
- [Download the browser-compatible MP4](https://raw.githubusercontent.com/NuhaAedh15/NAJEED-Drone-AI/main/NAJEED-Dashboard/static/drone_medical_rescue_web.mp4).


## Project Objectives

- Support search and rescue operations using drone technology.
- Identify individuals through real-time computer vision.
- Detect potential signs of unresponsiveness through body movement analysis.
- Detect and segment visible wounds.
- Identify potentially injured body areas.
- Explore a centralized interface for casualty monitoring.

## Key Features

- Real-time drone camera streaming
- Human detection and multi-person tracking
- Human pose estimation using 17 body keypoints
- Movement-based responsiveness estimation
- Five-second movement monitoring
- Wound detection and segmentation
- Injured body part localization
- Bounding box stabilization
- Drone movement controls
- Processed video recording
- Casualty monitoring dashboard

## Monitoring Dashboard

The `NAJEED-Dashboard` directory contains the project's web-based monitoring interface.

The dashboard was designed to support the visualization of casualty assessment information and provide an accessible interface for emergency response scenarios.

The published dashboard is a standalone HTML demo with embedded styling, scripts, and media. The separate static files are retained as project assets. The Python drone pipeline runs separately; the browser does not receive live telemetry or control the drone.

Dashboard technologies include:

- HTML
- CSS
- JavaScript

## My Contribution

As a member of the NAJEED development team, my primary responsibilities included:

- Designing and developing the monitoring dashboard.
- Organizing the presentation of casualty assessment information.
- Designing the user interface for emergency monitoring.
- Contributing to project documentation and reporting.
- Collaborating with team members responsible for AI models and drone integration.

## Project Structure

```
NAJEED-Drone-AI/
│
├── NAJEED-Dashboard/
│   ├── dashboard.html
│   └── static/
│       ├── dashboard.js
│       ├── style.css
│       ├── najeed_logo2.png
│       └── drone_medical_rescue.mp4
├── pose_consciousness.py
├── wound_detection.py
├── drone_health.py
├── yolo11n-pose.pt
├── best.pt
├── style.css
├── requirements.txt
├── .gitignore
└── README.md
```

| File | Description |
|---|---|
| `pose_consciousness.py` | Main drone control, pose estimation, tracking and movement analysis |
| `wound_detection.py` | Wound segmentation and body part localization |
| `drone_health.py` | Standalone battery and temperature check helper (not called by the main script) |
| `yolo11n-pose.pt` | Pretrained human pose estimation model |
| `best.pt` | Fine-tuned wound segmentation model |
| `NAJEED-Dashboard/dashboard.html` | Published, self-contained interactive simulation |
| `requirements.txt` | Python dependencies |

## Artificial Intelligence Models

| Model | Purpose |
|---|---|
| YOLO11 Nano Pose | Person detection and extraction of 17 body keypoints |
| Fine-tuned YOLO segmentation model | Visible wound detection and segmentation |

The wound segmentation model is stored as `best.pt` and was fine-tuned from `yolo26n-seg.pt`.

## Movement and Responsiveness Analysis

The system monitors body movement using human pose keypoints over an approximately five-second observation period.

The current implementation uses two classification labels:

- `CONSCIOUS`: confirmed body movement is detected.
- `UNCONSCIOUS`: no confirmed body movement is detected for five continuous seconds.

Movement smoothing and confirmation across multiple frames help reduce unstable detections. Facial keypoints are excluded from the primary movement calculation.

These classifications are experimental movement-based indicators. Absence of movement does not medically establish unconsciousness.

## Wound Detection

The wound segmentation pipeline performs the following operations:

1. Detect visible wounds using `best.pt`.
2. Extract wound segmentation masks.
3. Associate detected wounds with the corresponding person.
4. Calculate wound positions.
5. Compare wound locations with human pose keypoints.
6. Estimate the affected body area.

Supported body areas:

- Head
- Torso
- Left arm
- Right arm
- Left leg
- Right leg

## System Architecture

```
              Drone Camera
                   │
                   ▼
           Person Detection
                   │
                   ▼
           Human Pose Estimation
                   │
        ┌──────────┴──────────┐
        ▼                     ▼
 Movement Analysis      Wound Detection
        │                     │
        ▼                     ▼
 5-Second Monitoring    Wound Segmentation
        │                     │
        ▼                     ▼
 Responsiveness         Person Association
 Estimation                   │
                              ▼
                    Body Part Localization
        │                     │
        └──────────┬──────────┘
                   ▼
             Visual AI Output
                   │
                   ▼
             Video Recording
```

## Technologies

| Category | Technologies |
|---|---|
| Programming | Python, JavaScript |
| Artificial Intelligence | Ultralytics YOLO |
| Computer Vision | OpenCV |
| Pose Estimation | YOLO11 Pose |
| Image Segmentation | YOLO Segmentation |
| Numerical Processing | NumPy |
| Drone Communication | DJITelloPy |
| Hardware | RoboMaster TT / DJI Tello |
| Dashboard | HTML, CSS, JavaScript |

## Installation and Setup

Clone the repository:

```bash
git clone https://github.com/NuhaAedh15/NAJEED-Drone-AI.git
cd NAJEED-Drone-AI
```

Use Python 3 and create a virtual environment (recommended):

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
python -m pip install -r requirements.txt
```

The browser dashboard can also be opened directly from `NAJEED-Dashboard/dashboard.html`, without installing Python dependencies.

Ensure the Python scripts and model weights are located in the project directory.

## Running the Drone System

1. Power on the RoboMaster TT / DJI Tello drone.
2. Connect the computer to the drone's Wi-Fi network.
3. Open the project directory.
4. Run the main Python script.

```bash
python pose_consciousness.py
```

The main script loads the pose estimation model and integrates the wound detection functions.

Operate the drone only in a controlled environment with appropriate safety precautions, adequate battery charge, and a clear landing area. The separate health-check helper is not automatically enforced by the main script.

## Drone Controls

| Key | Action |
|---|---|
| Space | Takeoff |
| L | Land |
| R | Rotate 360 degrees |
| W | Move forward |
| S | Move backward |
| A | Move left |
| D | Move right |
| I | Move up |
| K | Move down |
| E | Rotate right |
| Q | Rotate left |
| ESC | Exit and stop the system |

## Video Output

The processed drone stream is recorded as:

```
drone_medical_rescue.mp4
```

The recorded output may include detected individuals, pose skeletons, tracking IDs, movement classifications, wound segmentation and affected body areas.

## Project Limitations

- Movement-based classification cannot establish a person's actual medical consciousness status.
- Wound detection performance may be affected by lighting, distance, camera resolution and occlusion.
- The system requires a connected computer for AI inference.
- The dashboard is a simulated interface; it is not a live integration with the Python inference pipeline.
- Model accuracy, training dataset provenance, and clinical performance are not independently established in this repository.
- The prototype has not been established as a clinically validated emergency assessment system.

## Future Improvements

- Improve wound segmentation accuracy.
- Evaluate performance under different environmental conditions.
- Enhance casualty tracking and localization.
- Improve drone autonomy.
- Expand real-time integration between AI outputs and the monitoring dashboard.
- Explore GPS-based emergency location reporting.
- Conduct structured performance evaluation.

## Team and Attribution

NAJEED is a collaborative team project developed during a drone technology bootcamp.

This repository is a fork of the original project:

[Original NAJEED Repository](https://github.com/Maryam-alessi/NAJEED-Drone-AI)

Credit belongs to all contributing team members. The repository does not currently declare a software or model-weight license; consult the original contributors and applicable upstream terms before redistributing or reusing the code, weights, or media.

## Disclaimer

NAJEED is an educational and experimental prototype intended to explore AI-assisted search and rescue technologies. It is not a certified medical device and must not replace professional emergency assessment or medical decision-making.

---

**NAJEED — Exploring the intersection of artificial intelligence, drone technology, and emergency response.**
