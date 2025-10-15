# 🎨 Air Canvas – Virtual Drawing Using Hand Gestures

The **Air Canvas** project allows users to draw in the air using their **hand movements**, without touching the screen or mouse. It leverages **computer vision** techniques to track colored objects (like a fingertip or marker) and render real-time drawings on a virtual canvas.

---

## 📘 Overview

This project combines **OpenCV** and **Python** to create an interactive virtual drawing environment.  
By detecting the movement of a specific color object in front of a webcam, the system maps its trajectory on the screen, allowing users to draw shapes, write text, or doodle in the air.

---

## 🧠 Methodology

1. **Video Capture**
   - Used the computer’s webcam to continuously capture live video frames.

2. **Color Detection**
   - Implemented HSV (Hue, Saturation, Value) color masking to detect a particular color object (e.g., blue marker cap or finger with colored tape).

3. **Contour Detection**
   - Identified the largest contour of the detected color and calculated its centroid to track motion accurately.

4. **Drawing Mechanism**
   - Stored the points traced by the color object and displayed them as lines on a blank canvas.
   - Enabled color change and erasing options using virtual buttons on the screen.

---

## ⚙️ Tools & Libraries

- **Language:** Python  
- **Libraries Used:**
  - `opencv-python` – for image processing and color detection  
  - `numpy` – for numerical computations  
  - `collections` – for managing drawing points efficiently  

---

## 🚀 Steps to Run the Project

```bash
# Step 1: Clone the repository
git clone https://github.com/Khewna/Air-Canvas.git
cd Air-Canvas

# Step 2: Create a virtual environment (recommended)
python -m venv venv
venv\Scripts\activate  # for Windows
source venv/bin/activate  # for Mac/Linux

# Step 3: Install dependencies manually
pip install opencv-python numpy

# Step 4: Run the project
python air_canvas.py
