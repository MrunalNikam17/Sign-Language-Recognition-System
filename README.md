#  Sign Language Recognition System

A deep learning project that recognizes hand signs from the [Sign Language MNIST dataset](https://www.kaggle.com/datasets/datamunge/sign-language-mnist) using Convolutional Neural Networks (CNNs).  
This project includes preprocessing, model training with augmentation, evaluation, and research extensions for real-world applications.

---

## 📜 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Dataset](#dataset)
- [Model Architecture](#model-architecture)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [Future Work](#future-work)
- [License](#license)

---

## 📌 Overview
American Sign Language (ASL) provides a vital communication method for individuals who are deaf or hard of hearing.  
This project builds a robust sign language classifier using CNNs to automate ASL recognition.  
It can be extended to real-time recognition via webcam input.

---

## ✨ Features
- **Data preprocessing**: normalization, reshaping, one-hot encoding.
- **CNN model** with BatchNorm and Dropout for better generalization.
- **Data augmentation** to improve robustness.
- **Evaluation metrics**: accuracy, confusion matrix, classification report.
- **Model saving and loading** for deployment.
- **Research-ready**: extensible for transfer learning, real-time inference, or additional datasets.

---

## 📊 Dataset
We use the **Sign Language MNIST** dataset from Kaggle:
- **Sign_MNIST_train.csv** – training images and labels.
- **Sign_MNIST_test.csv** – test images and labels.
- Each image: 28×28 grayscale, labeled from A–Y (excluding J & Z due to motion requirements).

Download from: [Kaggle Dataset](https://www.kaggle.com/datasets/datamunge/sign-language-mnist)  
Or use `kagglehub` to fetch automatically.

---

## 🧠 Model Architecture
Input (28x28x1)
→ Conv2D(32 filters, 3×3) + BatchNorm + ReLU
→ MaxPooling2D
→ Conv2D(64 filters, 3×3) + BatchNorm + ReLU
→ MaxPooling2D
→ Conv2D(128 filters, 3×3) + BatchNorm + ReLU
→ Flatten
→ Dense(256) + Dropout
→ Dense(25, softmax)



---

## 💻 Installation
```bash
git clone https://github.com/yourusername/deepsign.git
cd deepsign
pip install -r requirements.txt


