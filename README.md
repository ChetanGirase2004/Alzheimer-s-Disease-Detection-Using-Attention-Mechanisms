# 🧠 Alzheimer’s Disease Detection using Attention Mechanisms

A deep learning-based system for **Alzheimer’s stage classification from MRI scans**, leveraging **DenseNet-121 with Spatial Attention** to improve feature focus and diagnostic performance.

---

## 🚀 Project Overview

This project builds an intelligent pipeline to classify brain MRI images into **four stages of Alzheimer’s disease**:

* Non-Demented
* Very Mild Demented
* Mild Demented
* Moderate Demented

The model integrates **attention mechanisms** to highlight critical brain regions and improve classification accuracy.

---

## 🏗️ Model Architecture

* **Backbone:** DenseNet-121 (ImageNet pretrained)
* **Attention:** Spatial Attention (7×7 kernel)
* **Head:** Fully Connected Layers + BatchNorm + ReLU + Dropout
* **Loss Function:** Focal Loss (class-weighted)
* **Optimizer:** Adam (weight decay = 1e-4)
* **Scheduler:** ReduceLROnPlateau
* **Training Strategy:** Warm-up + Fine-tuning

---

## 📊 Performance Metrics

| Metric             | Value  |
| ------------------ | ------ |
| **Test Accuracy**  | 84.78% |
| **Macro AUC-ROC**  | 0.9675 |
| **Macro F1-Score** | 0.8872 |
| **Parameters**     | 7.6M   |
| **Test Samples**   | 6,400  |

---

## 📈 Class-wise Performance

| Class            | Precision | Recall | F1 Score |
| ---------------- | --------- | ------ | -------- |
| NonDemented      | 0.9194    | 0.7987 | 0.8548   |
| VeryMildDemented | 0.7730    | 0.8527 | 0.8109   |
| MildDemented     | 0.8281    | 1.0000 | 0.9060   |
| ModerateDemented | 0.9552    | 1.0000 | 0.9771   |

---

## 📂 Dataset Details

* **Source:** Kaggle Alzheimer’s MRI Dataset
* **Image Size:** 224×224 (Grayscale)
* **Classes:** 4
* **Train:** 5,440 images
* **Validation:** 960 images
* **Test:** 6,400 images

### ⚠️ Class Imbalance

* NonDemented: 50%
* VeryMild: 35%
* Mild: 14%
* Moderate: ~1%

Handled using **class-weighted focal loss**

---

## 📊 Results & Visualizations

### 🧪 Model Prediction Interface

* Upload MRI scan
* Predict severity stage
* Confidence score output

### 🔍 Attention & Interpretability

* Intensity maps
* Overlay visualization
* Attention heatmaps

### 📉 Training Insights

* Training vs Validation Loss
* Accuracy curves

### 📊 Confusion Matrix

* Class-wise prediction distribution
* Percentage-based evaluation

---

## ⚡ Ablation Study

| Metric        | Baseline | Proposed Model | Improvement |
| ------------- | -------- | -------------- | ----------- |
| Accuracy      | 35.64%   | 84.78%         | +49.14%     |
| Macro AUC     | 0.7934   | 0.9675         | +0.1741     |
| F1 (Moderate) | 0.4322   | 0.9771         | +0.5449     |

---

## 💡 Key Features

✔ Attention-enhanced feature learning
✔ Handles class imbalance effectively
✔ High AUC for medical reliability
✔ Interpretable predictions (heatmaps)
✔ End-to-end pipeline (EDA → Model → UI)

---


## 🛠️ Tech Stack

* Python
* PyTorch
* NumPy, Pandas
* Matplotlib, Seaborn
* OpenCV
* Streamlit (for UI)

---

## 📌 Future Improvements

* Add 3D MRI support
* Deploy using cloud (AWS / GCP)
* Integrate explainable AI (Grad-CAM++)
* Improve minority class performance

---

## 👨‍💻 Author

**Chetan Girase**
B.Tech AI & ML



---
