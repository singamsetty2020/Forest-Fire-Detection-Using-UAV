# 🔥 Forest Fire Detection Using UAV Monitoring Video Images

A Python-based forest fire detection system that identifies fire from UAV (Unmanned Aerial Vehicle) monitoring videos using image processing techniques. The application processes video frames to detect fire based on colour features, motion detection, and feature extraction, helping in the early identification of forest fires.

---

## 📌 Project Overview

Forest fires are one of the major natural disasters that cause severe damage to forests, wildlife, and the environment. Early detection is essential to minimize destruction and enable faster response.

This project uses UAV video footage and image processing techniques to automatically detect fire in forest regions. The system analyzes each video frame, identifies fire-related colour patterns, detects motion, and displays whether fire is present.

---

## 🎯 Objectives

- Detect forest fire at an early stage.
- Reduce human effort in forest monitoring.
- Improve detection accuracy using image processing.
- Support real-time UAV video monitoring.
- Minimize environmental damage through early alerts.

---

## ✨ Features

- Upload UAV monitoring videos.
- Automatic fire detection.
- Motion detection using frame differencing.
- HSV colour-based fire detection.
- Real-time video processing.
- GUI developed using Tkinter.
- Displays "Fire Detected" or "No Fire Detected".

---

## 🛠 Technologies Used

| Technology | Purpose |
|------------|---------|
| Python 3.7.9 | Programming Language |
| OpenCV | Image & Video Processing |
| NumPy | Numerical Operations |
| Tkinter | Graphical User Interface |
| TensorFlow | Machine Learning Support |
| Keras | Deep Learning Library |
| Matplotlib | Visualization |
| Pandas | Data Handling |

---

## 🏗 Project Workflow

1. Upload UAV video.
2. Read the video frame by frame.
3. Apply Gaussian Blur to remove noise.
4. Convert the frame from BGR to HSV colour space.
5. Detect fire colours using HSV thresholds.
6. Perform motion detection using frame differencing.
7. Analyze the detected region.
8. Display the detection result.

---

## 📂 Project Structure

```
ForestFireDetection
│
├── Documents
│   ├── Project Report.pdf
│   ├── Project Report.docx
│   ├── Presentation.pptx
│   └── Project Screenshot.png
│
├── UAV_Videos
│   ├── 2646933_hd_1920_1080_24fps.mp4
│   └── videoplayback.mp4
│
├── Main.py
├── run.bat
├── requirements.txt
└── README.md
```

---

## ⚙ Installation

Clone the repository

```bash
git clone https://github.com/yourusername/Forest-Fire-Detection-Using-UAV.git
```

Move into the project folder

```bash
cd ForestFireDetection
```

Install the required libraries (python should be version of 3.7.0 or 3.7.something)

```bash
pip install -r requirements.txt
```

Run the project

```bash
python Main.py
```

---

## 📷 Output

The application opens a graphical user interface where users can:

- Upload a UAV video.
- Detect forest fire automatically.
- View the processed motion image.
- Display the detection result in real time.

---

## 📚 Applications

- Forest Fire Monitoring
- Disaster Management
- Environmental Protection
- Wildlife Conservation
- UAV Surveillance Systems

---

## ✅ Advantages

- Early fire detection.
- Real-time monitoring.
- Reduces manual inspection.
- Covers large forest areas.
- Easy to use graphical interface.

---

## 🚀 Future Enhancements

- Deep Learning based fire detection.
- Live drone video streaming.
- GPS location tracking.
- SMS/Email alert system.
- Cloud deployment for remote monitoring.

---

## 👩‍💻 Author

**Lakshmi Akhila**

B.Tech – Artificial Intelligence & Machine Learning

---

## 📄 License

This project is developed for educational and academic purposes.