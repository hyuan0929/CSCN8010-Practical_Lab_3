# 🐱🐶 Cats vs Dogs Classification using CNN and VGG16

## 📌 Overview

This project explores a complete deep learning workflow for image classification using the Cats vs Dogs dataset (subset of 5000 images).

The objective is to compare:
- a custom-built Convolutional Neural Network (Vanilla CNN)
- a transfer learning model based on VGG16 (pre-trained on ImageNet)

The performance of both models is evaluated using multiple metrics and visual analysis techniques.

---

## 👥 Student Information

- Haibo Yuan (Student ID: 9010929)

---

## 📂 Dataset

- Dataset: Cats vs Dogs (subset of 5000 images)
- Structure:
  - Train set: 2000 images
  - Validation set: 1000 images
  - Test set: 2000 images
- Classes:
  - Cat (label 0)
  - Dog (label 1)

---

## ⚙️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

---

## 🔍 Project Workflow

### 1. Data Preprocessing
- Image resizing (150×150)
- Normalization (pixel values scaled to [0,1])
- Data augmentation applied to training set

---

### 2. Model 1: Vanilla CNN
- Custom convolutional neural network
- Multiple Conv + MaxPooling layers
- Dropout for regularization
- Achieved ~63% validation accuracy

---

### 3. Model 2: VGG16 (Transfer Learning)
- Pre-trained VGG16 (ImageNet weights)
- Frozen convolutional base
- Custom classification head
- Achieved ~90% validation accuracy

---

### 4. Model Evaluation
- Accuracy comparison
- Confusion matrix
- Classification report (precision, recall, F1-score)
- Precision-Recall curve (AP ≈ 0.97)

---

### 5. Error Analysis
- Visualization of misclassified images
- Observed errors mainly in:
  - ambiguous poses
  - similar textures/backgrounds

---

### 6. Best Model Reload (Reproducibility)
- Loaded saved best VGG16 model
- Re-evaluated on validation set
- Confirmed stable performance (~90% accuracy)

---

## 📊 Results Summary

| Model         | Validation Accuracy |
|--------------|--------------------|
| Vanilla CNN  | ~0.63              |
| VGG16        | ~0.90              |

✅ Transfer learning significantly improves performance and generalization.

---

## 🧠 Key Insights

- Training from scratch is limited by dataset size  
- Transfer learning provides strong feature extraction  
- Evaluation beyond accuracy (PR curve, confusion matrix) is essential  
- Misclassification analysis helps understand model weaknesses  

---

## 📁 Repository Structure
