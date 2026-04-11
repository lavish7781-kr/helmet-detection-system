# helmet-detection-system
AI-based helmet detection using computer vision
🪖 Helmet Detection System using AI/ML

📌 Overview

This project is an AI-based helmet detection system that identifies whether a person is wearing a helmet using computer vision and deep learning techniques.
It supports both image and video input and can detect multiple riders in a single frame.

---

🚀 Features

- ✅ Helmet detection on images
- ✅ Helmet detection on videos
- ✅ Multi-person detection in a single frame
- ✅ Confidence score display
- ✅ Custom model training support

---

🛠️ Tech Stack

- Python
- OpenCV
- YOLO (Ultralytics)
- PyTorch
- NumPy
- Matplotlib
---

📈 Model Performance (Accuracy)

- 🎯 Accuracy: ~90–93% (approx based on validation/testing)
- 📊 Confidence Score Range: 0.85 – 0.93
- 🧠 Model: YOLO (Ultralytics)
- 🖼️ Detection Capability:
  - Multiple riders in a single frame
  - Real-time detection (extendable)

---

📌 Observations

- High accuracy in clear daylight conditions
- Slight drop in performance in low light / blurred frames
- Works well with frontal and slightly angled views
---

📂 Project Structure

helmet-detection-system\
│
├── train_model.py        # Model training script\
├── image_test.py         # Test on images\
├── video_test.py         # Test on videos\
│
├── models/               # Saved trained model\
│
├── samples/              # Sample inputs\
│
├── requirements.txt      # Dependencies\
├── README.md             # Project documentation\

---

▶️ How to Run

1. Install Dependencies

pip install -r requirements.txt

2. Train Model

python train_model.py

3. Test on Image

python image_test.py

4. Test on Video

python video_test.py

---

📊 Model Details

- Model Used: YOLO (Ultralytics)
- Framework: PyTorch
- Capable of detecting helmets with confidence scores
- Works in real-time scenarios (extendable)

---
## 📂 Dataset
🔗 [Download Dataset](https://drive.google.com/file/d/1ooHv3ehP_xlovNjQS3dtaVq4FKKBKGpr/view?usp=sharing)

---

📸 Results

<p align="center">
  <img src="sample/result1.jpg" width="400"/>
  <img src="sample/result2.jpg" width="400"/>
</p>---

🎯 Applications

- Traffic rule enforcement
- Road safety monitoring
- Smart city surveillance systems

---

🔮 Future Improvements

- 🔹 Real-time webcam detection
- 🔹 Helmet + number plate detection
- 🔹 Deployment using Streamlit / Web App
- 🔹 Improve accuracy with larger dataset

---

👨‍💻 Author

Lavish Kumar

---
