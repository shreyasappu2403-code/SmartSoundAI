# 🎧 SmartSound AI
### Intelligent Audio-Based Transport Safety Monitoring System

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Flask](https://img.shields.io/badge/Flask-Backend-black?logo=flask)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-SVM-green)
![Audio Processing](https://img.shields.io/badge/Audio%20Processing-MFCC-purple)

**🎵 Listen. Analyze. Identify. 🚀**

---

## 🌟 About the Project

SmartSound AI is an intelligent audio classification web application that analyzes uploaded audio recordings and identifies different sound categories using Machine Learning.

The system uses **MFCC (Mel-Frequency Cepstral Coefficients)** for audio feature extraction and a trained **Support Vector Machine (SVM)** model for sound classification.

It provides a user-friendly interface to upload audio, analyze sounds and view prediction results with confidence scores.

## 🎯 Sound Categories

| Category | Description |
|---|---|
| 🚸 Children Playing | Children playing sound proxy |
| 🚨 Emergency Alarm | Emergency alarm sounds |
| 🚗 Engine Idling | Engine idling sound proxy |
| 📢 Vehicle Horn | Vehicle horn sounds |

## ✨ Key Features

- 🎵 Upload audio recordings.
- ▶️ Preview audio before analysis.
- 🤖 Machine learning-based sound classification.
- 📊 Display predicted category and confidence score.
- 📁 Maintain prediction history.
- 📈 View previous analysis results.

## 🖥️ Application Screenshots

### Dashboard
![Dashboard](Smartsoundai1.png)

### Audio Analysis
![Audio Analysis](Smartsoundai2.png)

### Prediction Results
![Prediction Results](Smartsoundai3.png)

## ⚙️ System Workflow

```text
       Audio Upload
            |
            v
    Audio Preprocessing
            |
            v
   MFCC Feature Extraction
            |
            v
     80 Numerical Features
            |
            v
       Feature Scaling
            |
            v
     SVM Classification
            |
            v
   Prediction + Confidence
            |
            v
      Display Results
```

## 🧠 Machine Learning Methodology

### 1. Audio Preprocessing
- Converts audio into mono format.
- Resamples audio to 22,050 Hz.
- Processes audio up to 4 seconds.

### 2. MFCC Feature Extraction
- Extracts 40 MFCC coefficients.
- Calculates mean and standard deviation for each coefficient.
- Produces 80 numerical features per audio recording.

### 3. Feature Scaling

The extracted audio features are scaled before being passed to the trained classification model.

### 4. SVM Classification

The trained Support Vector Machine model learns patterns from audio features and predicts the corresponding sound category.

## 🛠️ Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Audio Processing | Librosa, SoundFile |
| Feature Extraction | MFCC |
| Machine Learning | Support Vector Machine |
| Data Processing | NumPy, Pandas |
| Model Management | Scikit-learn, Joblib |
| Database | SQLite |

## 📂 Project Structure

```text
SmartSoundAI/
│
├── app.py
├── requirements.txt
│
├── audio_svm_new.pkl
├── audio_scaler_new.pkl
├── audio_encoder_new.pkl
│
├── train_new_model.py
├── extract_mfcc.py
├── test_new_model.py
│
├── templates/
│   └── index.html
│
├── static/
│   ├── script.js
│   └── style.css
│
├── Smartsoundai1.png
├── Smartsoundai2.png
└── Smartsoundai3.png
```

## 🚀 Installation and Execution

### Step 1: Clone the repository

```bash
git clone https://github.com/shreyasappu2403-code/SmartSoundAI.git
```

### Step 2: Open the project directory

```bash
cd SmartSoundAI
```

### Step 3: Install dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the application

```bash
python app.py
```

### Step 5: Open in your browser

```text
http://127.0.0.1:5000
```

## 👥 Team Members and Contributions

| Team Member | Technical Contribution |
|---|---|
| Uday KR | Frontend Development |
| Pallavi MV | Frontend Development |
| Sinchana A | Backend Development |
| Shreyas NS | Backend Development |

All team members contributed to project integration, testing and documentation.

## 🔮 Future Enhancements

- Real-time audio monitoring.
- Recognition of additional sound categories.
- Improved classification performance.
- Mobile application integration.
- Real-world transport safety applications.

## 🎯 Project Objective

To develop an intelligent audio classification system that recognizes different sound categories and provides useful information through a simple and user-friendly web application.

---

## ⭐ Explore Our Project

**GitHub Repository:** [SmartSound AI](https://github.com/shreyasappu2403-code/SmartSoundAI)

If you find this project interesting, consider giving the repository a ⭐!

**🎧 SmartSound AI — Making Audio Intelligence Smarter! 🚀**
