# 🖐️ Hand Gesture-Controlled System for PC Interaction

A real-time **touchless human-computer interaction system** that uses hand gestures to control essential PC functions. The project combines computer vision and hand tracking to provide an intuitive, hands-free way to interact with a computer.

## ✨ Features

* 🖱️ **Mouse Control** – Move the cursor and perform clicks using finger gestures.
* 📑 **Slide Navigation** – Navigate presentation slides using two- or three-finger swipe gestures.
* 🔊 **Volume Control** – Increase or decrease system volume using thumb-based gestures.
* 🔍 **Zoom Control** – Use pinch gestures to zoom in and out.
* ❌ **Close Tab** – Use a palm/cut gesture to simulate `Ctrl + W`.
* ⚡ **Real-Time Tracking** – Detects hand landmarks and gestures through a webcam.

## 🛠️ Technologies Used

* **Python**
* **OpenCV** – Real-time computer vision and webcam processing
* **MediaPipe** – Hand landmark detection and tracking
* **PyAutoGUI** – Simulating mouse and keyboard actions
* **Pycaw** – Controlling system audio volume

## 🔄 How It Works

```text
Webcam
   ↓
OpenCV Frame Capture
   ↓
MediaPipe Hand Detection
   ↓
Hand Landmark Tracking
   ↓
Gesture Recognition
   ↓
PyAutoGUI / Pycaw
   ↓
PC Action
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/your-username/hand-gesture-controlled-system.git
cd hand-gesture-controlled-system
```

Install the required dependencies:

```bash
pip install opencv-python mediapipe pyautogui pycaw
```

## ▶️ Run the Project

Start the application using:

```bash
python main.py
```

Make sure your **webcam is connected and accessible** before running the program.

## 🎯 Applications

* Touchless computer interaction
* Presentation control
* Accessibility assistance
* Smart PC control
* Human-computer interaction research
* Hands-free multimedia control

## 🚀 Future Enhancements

* Add more customizable gestures
* Support multiple operating systems
* Improve gesture recognition accuracy
* Add gesture-based media controls
* Provide a graphical interface for gesture customization

## 👩‍💻 Author

**Chereeshma**
Computer Science / Software Development Project

