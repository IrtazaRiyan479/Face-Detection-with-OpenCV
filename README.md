# Face Detection with OpenCV

A **modular Python project** for fast and accurate face detection in images and video streams. Designed to be more than just a demo — it’s a foundation for future computer vision projects like face recognition or emotion detection.

---

## Table of Contents

* [Overview](#overview)
* [Features](#features)
* [Tech Stack](#tech-stack)
* [Installation](#installation)
* [Usage](#usage)
* [Project Structure](#project-structure)
* [Future Enhancements](#future-enhancements)
* [Contributing](#contributing)
* [License](#license)

---

## Overview

This project uses OpenCV to detect faces in video files or live video streams. Unlike a simple one-off script, it is structured so you can **swap models, extend features, or adjust the processing pipeline** without breaking the system.

It handles:

* Multiple faces per frame
* Complex backgrounds and varying lighting conditions
* Real-time detection with minimal lag

This project is intended to be a reusable base for more advanced computer vision applications.

---

## Features

* Real-time face detection from video files or a webcam
* Clean and accurate bounding boxes
* Modular, easy-to-extend code structure
* Uses Haar cascades with optional DNN-based detection
* Lightweight Python dependencies

---

## Tech Stack

* **Python 3.11+**
* **OpenCV** – image and video processing
* **NumPy** – frame manipulation
* **Haar Cascades** – classic face and eye detection
* **DNN modules** – optional, for improved detection accuracy

---

## Installation

1. Clone the repository:

```bash
git clone https://github.com/IrtazaRiyan479/Face-Detection-with-OpenCV.git
cd Face-Detection-with-OpenCV
```

2. (Optional) Create and activate a virtual environment:

```bash
python -m venv venv
# Linux / macOS
source venv/bin/activate
# Windows
venv\Scripts\activate
```

3. Install dependencies:

```bash
pip install opencv-python numpy
```

---

## Usage

1. Run face detection on the sample video:

```bash
python face_recognition_nocomment.py
```

By default, the script processes `input.mp4` and saves the result to the `outputmp4/` directory.

2. For a fully annotated, step-by-step version of the pipeline, use:

```bash
python face_recognition_commented.py
```

3. To use a webcam instead of a video file, update the video source in the script:

```python
cap = cv2.VideoCapture(0)  # 0 = default webcam
```

---

## Project Structure

```
Face-Detection-with-OpenCV/
│
├── face_recognition_commented.py       # Step-by-step version with comments
├── face_recognition_nocomment.py       # Main detection script
├── haarcascade_frontalface_default.xml # Haar cascade for face detection
├── haarcascade_eye.xml                 # Haar cascade for eye detection
├── input.mp4                           # Sample input video
├── outputmp4/                          # Output video directory
├── LICENSE                             # MIT License
└── .gitignore
```

---

## Future Enhancements

* Add **emotion detection**
* Integrate **face recognition**
* Replace Haar cascades with **DNN-based models**
* Build a **GUI or web interface**

---

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m "Add new feature"`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a pull request

---

## License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.


