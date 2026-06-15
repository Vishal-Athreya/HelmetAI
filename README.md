# 🪖 HelmetAI - Real-Time Helmet Detection System

An AI-powered helmet compliance monitoring system built using YOLOv8, FastAPI, and modern web technologies.

The application detects individuals wearing helmets and those not wearing helmets from uploaded images and provides detailed analytics including compliance rates, detection statistics, confidence scores, and annotated results.

---

## 🚀 Live Demo

Frontend:
https://helmet-ai-six.vercel.app

Backend API:
https://huggingface.co/spaces/VKA69/helmet-detection

---

## Features

- Real-time helmet detection
- Custom-trained YOLOv8 model
- Image upload support
- Drag-and-drop interface
- Confidence threshold adjustment
- Annotated image generation
- Detection statistics dashboard
- Compliance rate calculation
- Download processed results
- Responsive design
- Dark / Light mode

---

## Tech Stack

### Frontend

- HTML5
- CSS3
- JavaScript
- Lucide Icons

### Backend

- FastAPI
- Python
- Ultralytics YOLOv8
- OpenCV
- Pillow

### Deployment

- Hugging Face Spaces
- Vercel

---

## System Architecture

User Upload
↓
Frontend (Vercel)
↓
FastAPI API
↓
YOLOv8 Inference Engine
↓
Detection Results
↓
Analytics Dashboard

---

## Detection Classes

| Class | Description |
|---------|------------|
| With Helmet | Person wearing a helmet |
| Without Helmet | Person not wearing a helmet |

---

## Model Training

1.Data:
• Got images from Kaggle, cleaned and managed through Roboflow.
• Split into 882 training images, 125 validation, 63 testing.
• All images standardized to 640x640 pixels.
• Two classes: 'With Helmet' and 'Without Helmet'.

2.Model:
• Used YOLOv8 Medium — a state-of-the-art single-stage object detector.
• Anchor-free: predicts object centers directly, better at handling objects at different sizes/angles.
• Used Transfer Learning from MS COCO weights — no need to train from scratch.

3.Training:
• Ran on Google Colab with a Tesla T4 GPU.
• Trained for 50 epochs, completed in ~30 minutes.
• Uses CIoU + DFL loss functions.

<img width="750" height="157" alt="Screenshot 2026-06-15 195150" src="https://github.com/user-attachments/assets/59cec33c-5a9e-4739-a074-748f0a705174" />

---

## API Endpoints

### Health Check

GET

```http
/health
```

Response

```json
{
  "status": "ok"
}
```

### Prediction

POST

```http
/predict
```

Form Data

```text
file
conf
```

Response

```json
{
  "helmet_count": 3,
  "no_helmet_count": 1,
  "total_detections": 4,
  "detections": []
}
```

---

## Screenshots

### Homepage
<img width="1852" height="862" alt="Screenshot 2026-06-15 195332" src="https://github.com/user-attachments/assets/6e45bed0-f5d1-4a6a-8248-fef0c3be0da1" />

<img width="1842" height="885" alt="Screenshot 2026-06-15 195351" src="https://github.com/user-attachments/assets/1be126b4-c181-4bc2-8621-801b1f6a9ccf" />

<img width="1835" height="683" alt="Screenshot 2026-06-15 195403" src="https://github.com/user-attachments/assets/747e9f63-43f4-4fcc-9c61-e108d78e127e" />

### Detection Result

<img width="1578" height="785" alt="Screenshot 2026-06-15 195454" src="https://github.com/user-attachments/assets/23ca7704-34ee-4d7e-9b13-87212f928d42" />

<img width="806" height="651" alt="Screenshot 2026-06-15 195555" src="https://github.com/user-attachments/assets/d74c8c82-98ab-4845-95a3-05cee5544dc2" />

<img width="810" height="650" alt="Screenshot 2026-06-15 195704" src="https://github.com/user-attachments/assets/7bbdad6e-fbae-454c-919b-d1bab955b716" />

<img width="827" height="685" alt="Screenshot 2026-06-15 200111" src="https://github.com/user-attachments/assets/e45995a4-65b9-45f8-a965-174c0f6fc0a2" />

<img width="825" height="725" alt="Screenshot 2026-06-15 200534" src="https://github.com/user-attachments/assets/95609032-3e69-4559-9a0a-0d7f1653a9cc" />

For Invalid Pictures 

<img width="786" height="477" alt="Screenshot 2026-06-15 200223" src="https://github.com/user-attachments/assets/9386e4d7-b257-456a-8b63-6de1eeea7177" />


---

## Deploy (GitHub + Vercel)

This repo is **frontend only**. The YOLO API runs separately on [Hugging Face Spaces](https://huggingface.co/spaces).

### 1. Push to GitHub

Upload or push these files to your repo root:

```text
index.html
api/config.js
vercel.json
README.md
LICENSE
```

### 2. Connect Vercel

1. Import your GitHub repo on [vercel.com](https://vercel.com)
2. Leave **Root Directory** empty (repo root is the frontend)
3. Framework preset: **Other**

### 3. Set environment variable

In Vercel → **Settings → Environment Variables**:

| Name | Value |
|------|--------|
| `BACKEND_URL` | Your Hugging Face Space URL (no trailing slash) |

Example: `https://your-username-your-space.hf.space`

Redeploy after saving.

### Local preview

```bash
python -m http.server 5500
```

Open `http://localhost:5500`. Detection uses demo mode locally unless you mock `/api/config`.

---

## Future Improvements

- Live webcam detection
- Video analysis
- Detection history
- PDF report generation
- User authentication
- Multi-camera monitoring
- Violation alert system

---

## Author

Vishal Athreya

AI & Machine Learning Engineering Student
