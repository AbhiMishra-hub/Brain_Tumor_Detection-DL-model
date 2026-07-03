# 🧠 Brain Tumor Detection using Deep Learning

## 📌 Project Overview

This project focuses on **Brain Tumor Classification from MRI images** using Deep Learning and Transfer Learning techniques. The model classifies brain MRI scans into one of the following four categories:

* Glioma
* Meningioma
* Pituitary
* No Tumor

---

## 🚀 Features

* MRI-based Brain Tumor Classification
* Transfer Learning using EfficientNetB0
* Data Augmentation for better generalization
* Four-class classification
* High training and validation accuracy
* Visualization of training and validation metrics

---

##  Tumor Classes

| Class      | Description                                           |
| ---------- | ----------------------------------------------------- |
| Glioma     | Tumor originating from glial cells in the brain       |
| Meningioma | Tumor arising from the meninges surrounding the brain |
| Pituitary  | Tumor located in the pituitary gland                  |
| No Tumor   | Healthy brain MRI without detectable tumor            |

---

## 🧠 Model Architecture

### Base Model

* EfficientNetB0 (Pre-trained on ImageNet)
* Top layers removed (`include_top=False`)

### Custom Classification Head

1. GlobalAveragePooling2D
2. Dense Layer
3. Dense Layer
4. Output Dense Layer (Softmax Activation)

### Data Augmentation

* Horizontal Flip

### Optimizer

* Adam Optimizer

### Loss Function

* Sparse Categorical Crossentropy

---

## 📊 Model Performance

### Training Metrics

| Metric   | Score  |
| -------- | ------ |
| Accuracy | 97.79% |
| Loss     | 0.0629 |

### Validation Metrics

| Metric              | Score  |
| ------------------- | ------ |
| Validation Accuracy | 90.81% |
| Validation Loss     | 0.3896 |

The model demonstrates strong performance on unseen validation data, indicating good generalization capability.

---


## 📂 Dataset

Dataset used for training and evaluation:

**Brain Tumor MRI Dataset**

Dataset Source:
https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset

The dataset contains MRI scans categorized into:

* Glioma
* Meningioma
* Pituitary
* No Tumor

---



##  Future Improvements

* Tumor localization using Grad-CAM visualization.
* Explainable AI (XAI) integration.
* Web application deployment using FastAPI and React.

