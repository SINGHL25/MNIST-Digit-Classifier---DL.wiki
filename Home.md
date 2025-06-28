Welcome to the MNIST-Digit-Classifier---DL wiki!
# 🧠 MNIST Digit Classifier – Deep Learning Project

Welcome to the **MNIST-Digit-Classifier---DL** Wiki!

This project is a beginner-to-intermediate level deep learning application built using **TensorFlow/Keras** to classify handwritten digits (0–9) from the **MNIST** dataset.

---

## 🗂️ Project Overview
- Input: 28x28 grayscale images of handwritten digits
- Model: Convolutional Neural Network (CNN)
- Frameworks: TensorFlow, Keras, NumPy, Matplotlib
- Output: Probability of each class (0–9), with predicted digit

---

## 📦 Architecture
```plaintext
Input (28x28x1) → Conv2D → ReLU → MaxPooling → Conv2D → ReLU → MaxPooling → Flatten → Dense → Output (Softmax)
