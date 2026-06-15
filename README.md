# 🪖 HelmetAI - Real-Time Helmet Detection System

An AI-powered helmet compliance monitoring system built using YOLOv8, FastAPI, and modern web technologies.

The application detects individuals wearing helmets and those not wearing helmets from uploaded images and provides detailed analytics including compliance rates, detection statistics, confidence scores, and annotated results.

---

## 🚀 Live Demo

Frontend:
[Add Vercel URL]

Backend API:
[Add Hugging Face URL]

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

(Add Screenshot)

### Detection Result

(Add Screenshot)

### Analytics Dashboard

(Add Screenshot)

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
