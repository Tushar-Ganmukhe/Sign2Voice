# 🖐️ Sign2Voice — Real-Time ISL Sign Language to Voice Converter

**Sign2Voice** is an AI-powered real-time **Indian Sign Language (ISL) recognition system** that converts hand gestures into text and speech.

The system uses **Computer Vision, Deep Learning, and Text-to-Speech** technologies to recognize sign language gestures captured through a camera and convert them into understandable voice output.

---

## 🎯 Project Objective

The main objective of Sign2Voice is to reduce the communication gap between people who use sign language and people who do not understand it.

The system captures a user's hand gesture through a webcam, identifies the gesture using a trained **Convolutional Neural Network (CNN)**, converts the prediction into a character/text representation, and finally produces speech using a **Text-to-Speech (TTS)** engine.

---

## 🚀 How It Works

```text
        Webcam
           ↓
     Capture Video
           ↓
      OpenCV
           ↓
    Hand Detection
      MediaPipe
           ↓
     Image Preprocessing
           ↓
       CNN Model
           ↓
   Gesture Classification
           ↓
      Recognized Text
           ↓
    Text-to-Speech (TTS)
           ↓
        🔊 Voice
```

---

## ✨ Features

* 🖐️ Real-time hand gesture recognition
* 🇮🇳 Indian Sign Language (ISL) support
* 🤖 CNN-based deep learning model
* 📷 Real-time webcam input
* 👋 Hand detection using MediaPipe
* 📝 Converts gestures into recognizable characters
* 🔊 Converts recognized text into speech
* ⚡ Real-time prediction
* 💻 Can run on a local computer with a webcam
* 📈 Custom-trained image dataset

---

## 🧠 Technologies Used

| Technology             | Purpose                               |
| ---------------------- | ------------------------------------- |
| **Python**             | Main programming language             |
| **TensorFlow / Keras** | Deep learning model                   |
| **CNN**                | Sign gesture classification           |
| **OpenCV**             | Video capture and image processing    |
| **MediaPipe**          | Hand detection and tracking           |
| **NumPy**              | Numerical operations                  |
| **pyttsx3**            | Text-to-speech                        |
| **gTTS**               | Google Text-to-Speech                 |
| **Jupyter Notebook**   | Model development and experimentation |

---

## 📊 Dataset

The model was trained using an **Indian Sign Language hand gesture dataset**.

The dataset contains images representing different ISL gestures.

### Classes

The primary dataset contains:

* **A–Z → 26 alphabet classes**

The project was also extended to explore:

* **0–9 → 10 digit classes**

This gives a potential total of **36 classes**.

### Custom Dataset

A custom dataset was also created for the project.

```text
Dataset
│
├── A
├── B
├── C
├── D
├── ...
├── X
├── Y
└── Z
```

Each class contains hundreds of hand gesture images used for training the CNN model.

---

## 🧠 Deep Learning Model

The main recognition model is based on a **Convolutional Neural Network (CNN)**.

The CNN learns visual patterns from hand gesture images and predicts the corresponding sign class.

### CNN Architecture

```text
Input Image
128 × 128
     ↓
Conv2D
     ↓
MaxPooling2D
     ↓
Conv2D
     ↓
MaxPooling2D
     ↓
Flatten
     ↓
Dense
     ↓
Dropout
     ↓
Output Layer
     ↓
Predicted Gesture
```

The input images are resized to:

```text
128 × 128 pixels
```

The model learns important visual features such as:

* Hand shape
* Finger positions
* Finger orientation
* Gesture structure
* Spatial patterns

---

## 🔄 Image Processing Pipeline

Before sending an image to the CNN, preprocessing is performed.

```text
Camera Frame
     ↓
Detect Hand
     ↓
Extract Hand Region
     ↓
Resize Image
     ↓
Normalize Pixel Values
     ↓
CNN Prediction
```

This preprocessing helps provide the model with a consistent input format.

---

## 🖐️ Hand Detection

**MediaPipe** is used to detect and track the user's hand from the webcam.

This allows the system to focus on the hand gesture rather than processing the entire camera frame.

```text
Webcam Frame
     ↓
MediaPipe
     ↓
Hand Detection
     ↓
Hand Region
     ↓
CNN
```

---

## 🔊 Text-to-Speech

After the CNN recognizes the gesture, the predicted character/text is passed to a Text-to-Speech engine.

For example:

```text
Hand Gesture
     ↓
CNN
     ↓
"A"
     ↓
Text-to-Speech
     ↓
🔊 "A"
```

The project uses libraries such as **pyttsx3** and **gTTS** for speech generation.

---

## 🔬 Experimental Architecture

In addition to the CNN-based approach, a **CNN + LSTM architecture** was explored.

The idea is:

```text
Video Frames
     ↓
CNN
     ↓
Spatial Features
     ↓
LSTM
     ↓
Temporal Patterns
     ↓
Gesture Prediction
```

The CNN extracts spatial features from individual frames, while the LSTM can learn patterns across multiple frames.

This approach is useful when recognizing gestures that involve movement over time.

---

## 📁 Project Structure

```text
Main_s2V/
│
├── .vscode/
│
├── dataset - Gesture Speech/
│   ├── a/
│   ├── b/
│   ├── c/
│   ├── d/
│   ├── e/
│   ├── f/
│   ├── g/
│   ├── h/
│   ├── i/
│   ├── j/
│   ├── k/
│   ├── l/
│   ├── m/
│   ├── n/
│   ├── o/
│   ├── p/
│   ├── q/
│   ├── r/
│   ├── s/
│   ├── t/
│   ├── u/
│   ├── v/
│   ├── w/
│   ├── x/
│   ├── y/
│   └── z/
│
├── Indian-Sign-Language-Recognition/
│   ├── .idea/
│   ├── Code/
│   ├── Images/
│   ├── Scripts/
│   ├── .gitignore
│   ├── model2.h5
│   ├── pyvenv.cfg
│   ├── README.md
│   └── requirements.txt
│
├── instance/
│   └── database.db
│
├── isl_env/
│   ├── Include/
│   ├── Lib/
│   ├── Scripts/
│   ├── share/
│   └── pyvenv.cfg
│
├── isl_env_final/
│
├── static/
│   ├── logo.jpg
│   └── style.css
│
├── templates/
│   ├── index.html
│   ├── login.html
│   └── signup.html
│
├── app.py
├── Final_1.py
├── gestures.txt
├── infrmatin.txt
├── key_point.py
├── keypoint_model.h5
├── keypoint.csv
├── login_details.txt
├── model.h5
├── Run.py
├── test final.py
├── test2.py
├── training.py
└── training2.py
```

### 📂 Main Components

| File / Folder                       | Purpose                                                       |
| ----------------------------------- | ------------------------------------------------------------- |
| `dataset - Gesture Speech/`         | Contains the gesture image dataset organized into A–Z classes |
| `Indian-Sign-Language-Recognition/` | Main recognition project and supporting resources             |
| `Code/`                             | Source code related to sign-language recognition              |
| `Images/`                           | Project images and visual resources                           |
| `Scripts/`                          | Supporting scripts                                            |
| `model.h5`                          | Trained deep learning model                                   |
| `model2.h5`                         | Additional trained model                                      |
| `keypoint_model.h5`                 | Model trained using hand keypoint data                        |
| `keypoint.csv`                      | Extracted hand keypoint dataset                               |
| `training.py`                       | Model training code                                           |
| `training2.py`                      | Additional training implementation                            |
| `Final_1.py`                        | Main/final processing script                                  |
| `Run.py`                            | Script for running the application                            |
| `key_point.py`                      | Hand keypoint extraction/processing                           |
| `app.py`                            | Web application backend                                       |
| `templates/`                        | HTML pages for the web application                            |
| `static/`                           | CSS and image files used by the web interface                 |
| `instance/database.db`              | Application database                                          |
| `gestures.txt`                      | Gesture-related information                                   |
| `requirements.txt`                  | Python dependencies                                           |
| `README.md`                         | Project documentation                                         |

### 🧠 Model Files

The project contains multiple trained models for experimentation and recognition:

```text
model.h5
   │
   └── Main trained recognition model

model2.h5
   │
   └── Additional trained model

keypoint_model.h5
   │
   └── Hand-keypoint based model
```

### 🌐 Web Application

The project also contains a web interface:

```text
app.py
   │
   ├── templates/
   │   ├── index.html
   │   ├── login.html
   │   └── signup.html
   │
   ├── static/
   │   ├── logo.jpg
   │   └── style.css
   │
   └── instance/
       └── database.db
```

This structure allows the Sign2Voice system to provide a web-based interface in addition to the underlying sign-language recognition model.


## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/Tushar-Ganmukhe/Sign2Voice.git
```

### 2. Navigate to the project

```bash
cd Sign2Voice
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

### Windows

```bash
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

Connect a webcam and run:

```bash
python app.py
```

The application will:

1. Open the webcam.
2. Detect the user's hand.
3. Extract the hand gesture.
4. Send the image to the trained CNN model.
5. Predict the corresponding sign.
6. Convert the prediction into speech.

---



## 📈 Model Performance

The performance of the model depends on:

* Dataset quality
* Number of training images
* Lighting conditions
* Hand position
* Background
* Camera quality
* Similarity between different gestures

The model was evaluated using standard classification metrics such as:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## ⚠️ Limitations

Although Sign2Voice can recognize predefined gestures, it has some limitations:

* Recognition depends on the trained gesture classes.
* Poor lighting can affect detection.
* Occluded hands can reduce prediction accuracy.
* Similar-looking gestures may be difficult to distinguish.
* The current system primarily focuses on individual signs rather than complete continuous ISL sentences.
* Real-world ISL contains facial expressions, body movements, grammar, and temporal context that are not completely represented by a static image classifier.

---

## 🔮 Future Improvements

Future versions of Sign2Voice can include:

### 1. Continuous Sign Language Recognition

Instead of recognizing individual characters, the system could recognize complete words and sentences.

```text
Multiple Gestures
       ↓
Sequence Model
       ↓
Word / Sentence
       ↓
Speech
```

### 2. Transformer-Based Recognition

Transformers could be explored for better temporal modeling and sequence recognition.

### 3. Larger Dataset

Training with more diverse users, backgrounds, lighting conditions, and hand orientations could improve generalization.

### 4. Mobile Application

The system could be converted into an Android application for portable real-time ISL recognition.

### 5. Better Language Processing

A language model could be added to convert recognized signs into grammatically meaningful sentences.

### 6. Two-Way Communication

A future version could support:

```text
ISL → Text → Speech

Speech → Text → ISL
```

This would make the system a more complete communication assistant.

---

## 🏆 Achievement

The **Sign2Voice** project received **2nd Prize** in the **Community Engagement Programme Exhibition 2025**.

The project demonstrated how Artificial Intelligence and Computer Vision can be applied to solve a real-world communication problem.

---

## 👨‍💻 Author

**Tushar Ganmukhe**

B.Tech — Artificial Intelligence & Data Science

Interested in:

* 🤖 Artificial Intelligence
* 📊 Data Science
* 🧠 Deep Learning
* 👁️ Computer Vision
* 🗣️ Natural Language Processing

---

## 📜 License

This project is developed for educational and research purposes.

---

## ⭐ Support

If you find this project useful or interesting, consider giving the repository a ⭐ on GitHub.

**Sign2Voice — Breaking communication barriers with AI. 🖐️ → 📝 → 🔊**
