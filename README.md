# 🚗 Driver Monitor AI – Real-Time Driver Drowsiness & Distraction Detection

## 📌 Project Overview

Driver Monitor AI is a computer vision-based application designed to monitor driver behaviour in real time using a webcam. It detects signs of driver drowsiness and distraction to help improve road safety and reduce accidents caused by fatigue and inattentiveness.

The system uses **Python, OpenCV, and MediaPipe** to analyze facial landmarks, eye movements, and driver activities. It provides alerts when potentially unsafe driving behaviour is detected.

## 🎯 Objectives

- Detect driver drowsiness in real time.
- Identify signs of distraction while driving.
- Monitor eye closure and facial movements.
- Detect phone usage and hand-related distractions.
- Generate alerts to warn drivers about unsafe behaviour.
- Demonstrate how AI and computer vision can contribute to road safety.

## ✨ Key Features

- **Real-Time Face Monitoring:** Uses a webcam to monitor the driver's face.
- **Drowsiness Detection:** Identifies prolonged eye closure and possible microsleep.
- **Distraction Detection:** Monitors facial direction and potential phone-related distractions.
- **Facial Landmark Detection:** Uses MediaPipe Face Landmarker for facial analysis.
- **Alert System:** Generates warnings when suspicious driver behaviour is detected.
- **Live Monitoring:** Processes webcam input continuously.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Image processing and webcam access |
| MediaPipe | Facial landmark and feature detection |
| Computer Vision | Real-time driver monitoring |
| HTML, CSS, JavaScript | Web interface (if enabled in the implementation) |

## 📂 Project Structure

```text
Driver-Monitor_AI/
│
├── driver_monitor/
│   └── Source code
│
├── models/
│   └── AI model files
│
├── samples/
│   └── Sample input files
│
├── tests/
│   └── Test files
│
├── web/
│   └── Web interface
│
├── requirements.txt
├── README.md
├── LICENSE
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/krishnavishwath/Driver-Monitor_AI.git
```

### 2. Navigate to the Project Folder

```bash
cd Driver-Monitor_AI
```

### 3. Create a Virtual Environment

```bash
python -m venv .venv
```

### 4. Activate the Virtual Environment

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python -m driver_monitor
```

Make sure your webcam is connected and accessible before starting the application.

## 🔍 Working Principle

1. The webcam captures the driver's live video.
2. OpenCV processes the video frames.
3. MediaPipe detects facial landmarks and facial features.
4. The system analyzes eye closure and other indicators of distraction.
5. When predefined unsafe behaviour conditions are met, the system generates an alert.
6. Monitoring continues in real time.

## 🚀 Applications

- Driver safety monitoring systems.
- Smart transportation solutions.
- Fleet management systems.
- Road accident prevention research.
- AI-based vehicle safety applications.

## 🔮 Future Enhancements

- Integration with IoT-based vehicle monitoring systems.
- Improved detection under different lighting conditions.
- Advanced driver behaviour analysis.
- Integration with vehicle alert systems.
- Mobile application support.
- Performance evaluation using real-world driving datasets.

## ⚠️ Disclaimer

This project is developed for educational and demonstration purposes. It is not a certified vehicle safety system and should not replace professional driver monitoring or safety equipment.

## 👨‍💻 Developer

**Krishna Vishwath**

First-Year B.E. – Artificial Intelligence and Machine Learning

Interested in Artificial Intelligence, Machine Learning, Computer Vision, and Software Development.

## 📜 License

This project is distributed under the MIT License. Refer to the `LICENSE` file for details.
