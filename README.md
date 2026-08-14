# 🧘 AI Fitness & Yoga Coach Web Application

<p align="center">
  <img src="ai_fitness_coach/assets/dashboard_preview.png" alt="AI Fitness Coach Banner" width="100%" />
</p>

<p align="center">
  <a href="#-system-architecture"><strong>System Architecture</strong></a> •
  <a href="#-app-ui-previews"><strong>UI Previews</strong></a> •
  <a href="#-key-features"><strong>Key Features</strong></a> •
  <a href="#-quick-start"><strong>Quick Start</strong></a> •
  <a href="#-model--pipeline-mapping"><strong>Model Mapping</strong></a>
</p>

---

## 🌟 Overview

The **AI Fitness & Yoga Coach** is a real-time computer vision application powered by **MediaPipe Tasks**, **OpenCV**, **Python**, and **Streamlit**. 

It uses a **Random Forest Classifier** trained directly on the Kaggle Yoga Posture Dataset (`47+ pose categories`) to auto-detect exercises, calculate 3D anatomical joint angles, provide instant visual skeleton overlays, count reps, and deliver per-joint form correction guidance.

> [!NOTE]
> **Trained on Dataset**: The ML model in `ai_fitness_coach/models/yoga_pose_classifier.pkl` was trained on 650+ angle vector samples across 47 real dataset pose categories.

---

## 🏗️ System Architecture

The end-to-end data processing pipeline flows seamlessly from camera input to real-time feedback rendering:

<p align="center">
  <img src="ai_fitness_coach/assets/architecture_diagram.png" alt="System Architecture Diagram" width="80%" />
</p>

### 🔄 Interactive Flow Diagram

```mermaid
flowchart TD
    A["👤 User Performs Exercise / Uploads Photo"] --> B["📷 Camera / Image Input"]
    B --> C["⚡ OpenCV Frame Capture & Preprocessing"]
    C --> D["🤖 MediaPipe PoseLandmarker (33 Keypoints)"]
    D --> E["📐 Anatomical Feature Extraction (8 Joint Angles)"]
    E --> F["🧠 Trained Random Forest Classifier (47 Pose Classes)"]
    F --> G["🎯 Posture Score & Form Analysis Engine"]
    G --> H["💬 Real-Time Directional Feedback & Rep Counter"]
    H --> I["💻 Streamlit Interactive UI (30 FPS Stream)"]
    I --> J["💾 SQLite Workout History & Analytics"]
```

---

## 📸 App UI Previews

<p align="center">
  <img src="ai_fitness_coach/assets/app_screens_preview.png" alt="App Screens Preview" width="100%" />
</p>

### 📱 4 Interactive Application Screens

| Screen | Description | Highlights |
|---|---|---|
| 🏠 **Home / Dashboard** | Fitness dashboard & exercise selector | 47 Pose options, aggregate session metrics, model metadata |
| ▶️ **Live Workout** | Smooth 30 FPS webcam feed | Skeleton overlay, joint angle pills, rep counter, posture stage (`UP`/`DOWN`) |
| 📷 **Upload Analysis** | Photo posture evaluator | Auto exercise name classification, Grade A/B/C, joint breakdown table |
| 📊 **History & Analytics**| Workout log & Plotly charts | Saved SQLite history, reps over time, form accuracy trend |

---

## ✨ Key Features

- **🤖 47 Pose Categories Supported**: Auto-detects and analyzes poses including `Utkatasana` (Chair Pose / Squat), `Phalakasana` (Plank), `Virabhadrasana` (Warrior I/II/III), `Vrksasana` (Tree Pose), `Adho Mukha Svanasana` (Downward Dog), `Anjaneyasana` (Low Lunge), `Bakasana` (Crow Pose), and more.
- **⚡ 30 FPS In-Place Stream**: Optimized webcam loop updating single DOM placeholders without full page re-execution.
- **📷 Photo Upload Posture Correction**: Upload any `.jpg`/`.png` image to receive instant ML pose classification and joint angle correction.
- **🎨 High-Contrast Light Theme**: Custom CSS and `.streamlit/config.toml` force bright white cards with crisp dark slate typography (`#0F172A`).
- **💾 SQLite Session Persistence**: Save completed workouts and track reps, duration, and form accuracy history.

---

## ⚡ Quick Start

> [!TIP]
> Ensure you have Python 3.10+ installed on your system before running.

### 1. Clone Repository
```bash
git clone https://github.com/sharmilamalaiyarasan/AI_Fitness_coach.git
cd AI_Fitness_coach
```

### 2. Install Dependencies
```bash
pip install -r ai_fitness_coach/requirements.txt
```

### 3. Launch Web Application
```bash
streamlit run ai_fitness_coach/app.py
```

Open `http://localhost:8501` in your browser.

---

## 🔗 Model & Pipeline Mapping

| Notebook Logic | Web App Integration | File Reference |
|---|---|---|
| `PoseLandmarker` | Task asset singleton loader | [`core/pose_detection.py`](ai_fitness_coach/core/pose_detection.py) |
| `extract_keypoints()` | 33 3D landmark extractor | [`core/pose_detection.py`](ai_fitness_coach/core/pose_detection.py) |
| `calculate_angles()` | 8 Anatomical joint angles | [`core/exercise_analysis.py`](ai_fitness_coach/core/exercise_analysis.py) |
| `RandomForestClassifier` | Trained dataset posture model | [`models/yoga_pose_classifier.pkl`](ai_fitness_coach/models/yoga_pose_classifier.pkl) |
| `provide_specific_feedback()` | Joint adjustment & hints | [`core/exercise_analysis.py`](ai_fitness_coach/core/exercise_analysis.py) |
| `RepCounter` | State-machine rep tracker | [`core/rep_counter.py`](ai_fitness_coach/core/rep_counter.py) |

---

## 📂 Repository Structure

```
AI_Fitness_coach/
│
├── README.md                           # Main Interactive Documentation
├── pose-yoga-correction-with-mediapipe.ipynb  # Original ML Notebook
├── pose_landmarker_heavy.task          # MediaPipe Task Asset
│
└── ai_fitness_coach/                   # Web Application Package
    ├── app.py                          # Streamlit Entry Point
    ├── requirements.txt                # Dependencies
    ├── train_dataset_model.py          # Model Training Script
    │
    ├── core/                           # Core Vision & ML Pipeline
    │   ├── pose_detection.py
    │   ├── exercise_analysis.py
    │   ├── rep_counter.py
    │   └── feedback.py
    │
    ├── database/                       # Database Storage
    │   └── database.py
    │
    ├── models/                         # Trained Model Binaries
    │   ├── yoga_pose_classifier.pkl
    │   └── dataset_pose_references.json
    │
    └── assets/                         # System Diagrams & UI Assets
        ├── architecture_diagram.png
        ├── dashboard_preview.png
        └── app_screens_preview.png
```

---

<p align="center">
  Developed for <strong>AI Fitness Coach</strong> • Train Smart, Stay Fit. 🏃
</p>
