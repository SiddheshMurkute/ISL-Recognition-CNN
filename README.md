# 🇮🇳 Indian Sign Language (ISL) Recognition using CNN (PyTorch)

This project implements an **Indian Sign Language (ISL) recognition system** using a
**Convolutional Neural Network (CNN)** built with **PyTorch**.  
The model classifies grayscale hand gesture images into **35 ISL classes**
(Alphabets **A–Z** and Numbers **1–9**).

The implementation follows a **clear, minimal, and academically correct pipeline**,
with emphasis on correctness, reproducibility, and result analysis.

---

## 🚀 Key Features

- CNN-based image classification using **PyTorch**
- Grayscale image preprocessing using **OpenCV**
- Fixed input resolution: **64 × 64**
- Automatic class detection from dataset folders
- Train–test split using **scikit-learn**
- Model evaluation using:
  - Accuracy
  - Precision, Recall, F1-score
  - Confusion Matrix
- Visualization of:
  - Training vs Testing accuracy history
  - Class-wise confusion matrix

---

## 🧠 Model Architecture

- **Input**: 1-channel grayscale images (64×64)
- **Architecture**:
  - Convolution Layer 1 → ReLU → MaxPooling
  - Convolution Layer 2 → ReLU → MaxPooling
  - Fully Connected Layer
  - Output Layer (35 classes)
- **Loss Function**: CrossEntropyLoss
- **Optimizer**: Adam
- **Framework**: PyTorch

> The architecture is intentionally kept simple and interpretable for
> academic evaluation and learning purposes.

---

## 📊 Results & Evaluation

### 📈 Accuracy History

The accuracy history graph shows **training and testing accuracy across epochs**,
helping analyze learning behavior and generalization.

---

### 🔍 Confusion Matrix

The confusion matrix provides a **class-wise breakdown of predictions**,
highlighting correct classifications and visually similar signs.
