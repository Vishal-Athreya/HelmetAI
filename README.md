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
| Helmet | Person wearing helmet |
| No Helmet | Person not wearing helmet |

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

## Installation

### Backend

```bash
git clone https://github.com/yourusername/HelmetAI-YOLOv8.git

cd backend

pip install -r requirements.txt

uvicorn app:app --reload
```

### Frontend

Open

```text
index.html
```

or

```bash
python -m http.server 5500
```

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
