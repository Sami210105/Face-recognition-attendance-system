# Face Recognition Attendance System

> Real-time face detection and recognition system that automates attendance logging — no manual entry required.

---

## What It Does

A desktop application that uses your webcam to detect and recognize faces in real time. When a registered student's face is identified, their attendance is automatically marked and saved to a CSV file. Built with a Tkinter GUI and packaged as a standalone Windows executable.

---

## Features

- Real-time face detection using OpenCV and Haar Cascade classifier
- LBPH (Local Binary Pattern Histogram) face recognizer trained on a custom dataset
- Student registration with ID and name stored in MySQL
- Automatic attendance logging to CSV on successful recognition
- Tkinter desktop GUI with camera feed, registration, and training screens
- Packaged as a standalone Windows `.exe` — no Python installation required

---

## How It Works

```
Register Student
      │
      ▼
Capture face samples via webcam → saved to data/ as grayscale images
      │
      ▼
Train Classifier (train.py)
      │
      ▼
Load images from data/ → convert to grayscale numpy arrays
→ LBPH Face Recognizer trained → saved as classifier.xml
      │
      ▼
Live Recognition (face_recognition.py)
      │
      ▼
Webcam feed → Haar Cascade detects face → LBPH predicts student ID
→ match found → log name + timestamp to attendance CSV
```

---

## Tech Stack

| Component | Technology |
|---|---|
| Face Detection | OpenCV + Haar Cascade (`haarcascade_frontalface_default.xml`) |
| Face Recognition | OpenCV LBPH (`cv2.face.LBPHFaceRecognizer`) |
| GUI | Tkinter + PIL |
| Database | MySQL (student registration) |
| Attendance Log | CSV |
| Packaging | PyInstaller (Windows `.exe`) |

---

## Project Structure

```
├── main.py                          entry point, loads all modules
├── Students.py                      student registration screen
├── face_recognition.py              live webcam recognition + attendance marking
├── train.py                         LBPH training on captured face samples
├── attendance.py                    attendance log viewer
├── Developer.py                     about/developer screen
├── help.py                          help screen
├── classifier.xml                   trained LBPH model
├── haarcascade_frontalface_default.xml   Haar Cascade for face detection
├── sam.csv                          attendance log
├── data/                            captured face image samples
├── build/                           PyInstaller build output
└── dist/                            standalone Windows .exe
```

---

## Running Locally

**Requirements:** Python 3.8+, MySQL running locally

```bash
pip install opencv-contrib-python pillow numpy mysql-connector-python
python main.py
```

**Or** run the prebuilt `.exe` directly from `dist/` — no Python needed.

---

## MySQL Setup

Create a database and update the connection config in `Students.py`:

```python
mysql.connector.connect(
    host="localhost",
    user="root",
    password="your_password",
    database="face_recognition"
)
```

---

Built by [Samidha Dhawale](https://github.com/Sami210105) — Computer Engineering, AISSMS Pune
