# Hand Gesture Recognition — Teachable Machine (Like / Dislike / Neutral)

A simple **web-based AI demo** built with [Google Teachable Machine](https://teachablemachine.withgoogle.com/) and **TensorFlow.js**.  
It detects three hand gestures — 👍 Like, 👎 Dislike, and ✋ Neutral — directly from your webcam in real time.

---

## 🎯 Overview

This project demonstrates how to:
- Train a lightweight CNN model with **Teachable Machine** (image classification)
- Export it as a **TensorFlow.js** model
- Load and run it locally in a simple **index.html**
- Display real-time prediction and confidence bars using your webcam

---

## 🧠 Classes

| Class | Description |
|-------|--------------|
| 👍 **Like** | Thumb up gesture |
| 👎 **Dislike** | Thumb down gesture |
| ✋ **Neutral** | No specific gesture / idle hand |

Each class trained with ~100 samples via webcam.

---

## 🧩 Model Architecture

- Trained using **Teachable Machine Image Project**
- Base: MobileNetV2 (Transfer Learning)
- Input: 224×224 RGB
- Output: 3-class softmax
- Exported as `model.json`, `metadata.json`, and `weights.bin`

---

## 🧪 Demo Preview

![Demo Output](assets/demo-output.png)

> Example of live inference showing confidence values and overall class probabilities.  
> The model uses **moving average smoothing (K = 8)** and **confidence threshold (0.75)** for stable predictions.

---

## 🚀 How to Run Locally

```bash
# Go to project folder
cd gesture-demo

# Run a simple local server
python -m http.server 8000

# Then open in browser
http://localhost:8000
