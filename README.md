#  Plant Disease Detection using Deep Learning

## Overview

A deep learning-based image classification model that detects 38 different plant diseases using leaf images.

Built using TensorFlow and MobileNetV2 Transfer Learning.

---

## Features

- Transfer Learning (MobileNetV2)
- TensorFlow/Keras
- Google Colab Training
- 38 Disease Classes
- Validation Accuracy: **95.84%**

---

## Tech Stack

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Google Colab

---

## Dataset

New Plant Diseases Dataset (Augmented)

Source:
https://www.kaggle.com/datasets/vipoooool/new-plant-diseases-dataset

---

## Model

Architecture:

Input Image
↓
MobileNetV2
↓
GlobalAveragePooling
↓
Dropout
↓
Dense(38)
↓
Prediction

---

## Future Improvements

- Fine-tune MobileNetV2
- Deploy using FastAPI
- Integrate with KrishiMitra
