# Sign Language to Text Conversion System

A two-way communication system that bridges the gap between deaf/hard-of-hearing individuals and the general public by converting ASL hand signs to text and text back to sign language.

Built as a Final Year Project at the **National University of Modern Languages (NUML), Islamabad** — BS Software Engineering, 2022.

---

## Overview

According to the World Health Organization, approximately **466 million people** worldwide are deaf or suffer from disabling hearing loss. This system aims to facilitate interaction between deaf people and those who do not understand sign language.

### Two Core Modules

**1. Sign Language → Text**
- User makes a hand gesture in front of the camera
- OpenCV captures and preprocesses the frame
- A CNN model classifies the gesture
- The recognized letter/word is displayed as text

**2. Text → Sign Language**
- User inputs text
- The system maps each letter/word to the corresponding ASL sign image
- Signs are displayed sequentially on screen

---

## Demo

| Sign to Text | Text to Sign |
|---|---|
| Camera captures gesture → CNN classifies → Text output | Text input → ASL sign images displayed |

---

## Tech Stack

| Component | Technology |
|---|---|
| Mobile App | Android Studio (Java) |
| Computer Vision | OpenCV 3.4.15 |
| ML Model | TensorFlow Lite (CNN) |
| Model Training | Python 3.7, TensorFlow/Keras |
| Dataset | ASL Alphabet — 29 classes |

---

## Project Structure

```
sign-language-to-text/
├── SignLanguageConversion/     # Android app
│   ├── app/                    # Main application source
│   │   ├── src/main/java/      # Java source code
│   │   ├── src/main/res/       # Layouts, drawables, assets
│   │   └── src/main/assets/    # TFLite model file
│   ├── openCVLibrary3415/      # OpenCV Android SDK
│   └── build.gradle
├── training/                   # Python model training scripts
├── dataset/                    # Dataset info (see below)
└── docs/                       # Proposal and presentation
```

---

## Getting Started

### Android App

**Requirements:**
- Android Studio (Arctic Fox or later)
- Android device or emulator (API 21+)
- OpenCV Android SDK 3.4.15

**Steps:**
1. Clone the repo:
   ```bash
   git clone https://github.com/Enggadil/sign-language-to-text.git
   ```
2. Open `SignLanguageConversion/` in Android Studio
3. Let Gradle sync complete
4. Place the trained `.tflite` model in `app/src/main/assets/`
5. Run on device or emulator

### Model Training

**Requirements:**
```bash
pip install tensorflow==2.x numpy opencv-python matplotlib scikit-learn
```

**Dataset:**
The dataset contains images for 29 ASL classes (A–Z + space, delete, nothing). Download it from [Kaggle — ASL Alphabet](https://www.kaggle.com/datasets/grassknoted/asl-alphabet) or use your own collected data.

**Train:**
```bash
cd training/
python train.py
```

This will output a `.tflite` model file ready to be deployed to the Android app.

---

## Model Architecture

The sign recognition model is a Convolutional Neural Network (CNN) trained on 64x64 RGB images:

```
Input (64x64x3)
  → Conv2D(32, 3x3, ReLU) → MaxPooling
  → Conv2D(64, 3x3, ReLU) → MaxPooling
  → Conv2D(128, 3x3, ReLU) → MaxPooling
  → Flatten → Dense(256, ReLU) → Dropout(0.4)
  → Dense(29, Softmax)
```

---

## Team

| Name | Roll No |
|------|---------|
| Adil Hussain | 12084 |
| Aqib Sajjad | 12082 |
| Abdullah Bin Ilyas | 12100 |

**Supervisor:** Madam Iqra Shahzad
**Institution:** National University of Modern Languages (NUML), Islamabad
**Degree:** BS Software Engineering — Final Year Project, 2022

---

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

## Acknowledgements

- [OpenCV](https://opencv.org/) for computer vision support
- [TensorFlow](https://tensorflow.org/) for model training and deployment
- [ASL Alphabet Dataset](https://www.kaggle.com/datasets/grassknoted/asl-alphabet) on Kaggle
