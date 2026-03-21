# 🎧 Emotion-Aware Music Recommendation System

## 🚀 Overview

An intelligent AI-powered application that detects a user's facial emotion in real-time and delivers personalized music recommendations. This project combines Computer Vision and Deep Learning to enhance user experience by adapting music to human emotions dynamically.

---

## ✨ Key Highlights

* Real-time facial emotion detection using webcam
* Deep Learning model (CNN) for accurate emotion classification
* Smart music recommendation system based on mood
* Supports 7 emotions: Happy, Sad, Angry, Neutral, Surprise, Fear, Disgust
* Interactive and user-friendly interface with Streamlit
* Optimized for fast and smooth performance

---

## 🛠️ Tech Stack

* **Language:** Python
* **Computer Vision:** OpenCV
* **Data Processing:** NumPy, Pandas
* **Deep Learning:** TensorFlow, Keras
* **Frontend/UI:** Streamlit

---

## 🧠 Model Details

* **Architecture:** Convolutional Neural Network (CNN)
* **Dataset:** FER2013
* **Input Shape:** 48 × 48 grayscale images
* **Classes:** 7 emotion categories
* Designed for real-time inference with high efficiency

---

## 📂 Project Structure

Emotion-Based-MusicPlayer/
│
├── models/ (trained model)
├── data/ (dataset files)
├── src/ (core logic & scripts)
├── notebooks/ (experiments & training)
├── haarcascade/ (face detection model)
├── screenshots/ (results)
├── app.py (Streamlit UI)
├── requirements.txt
└── README.md

---

## ▶️ Execution Guide

**1. Clone Repository**
git clone https://github.com/your-username/emotion-music-recommender.git
cd emotion-music-recommender

**2. Install Dependencies**
pip install -r requirements.txt

**3. Run Application**

Run via Python:
python src/capture.py

Run via Streamlit (Recommended):
streamlit run app.py

---

## 📈 Impact & Use Cases

* Personalized entertainment systems
* Mood-aware applications
* Human-computer interaction research
* Smart assistants and wellness apps

---

## 🔮 Future Scope

* Integration with Spotify/YouTube APIs
* Deployment on cloud platforms
* Mobile application development
* Advanced UI/UX enhancements

---

## 👨‍💻 Author

Epanagandla ManojRoshan

---

## ⭐ Why This Project Stands Out

This project demonstrates the practical application of AI in real-world scenarios by combining emotion recognition with recommendation systems, showcasing skills in Deep Learning, Computer Vision, and full-stack deployment.

---


## 📸 Output

![Emotion Detection](screenshots/output.png)

