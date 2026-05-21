# 🧠 Brain Tumor Detection and Classification Using MRI Images

> Classifying brain MRI scans into 4 categories using classical Machine Learning with frequency-based and intensity-based feature extraction — achieving **89.93% accuracy** with KNN.

---

## 📌 Project Description

Brain tumors are among the most critical medical conditions requiring fast and accurate diagnosis. Manual interpretation of MRI scans is time-consuming and prone to human error. This project builds an automated classification system that takes brain MRI images as input and predicts the tumor type using classical ML models combined with two distinct feature extraction strategies.

We compare **frequency-based** (e.g., FFT/DCT) and **intensity-based** (e.g., pixel statistics, texture) feature extraction methods across 5 machine learning classifiers to identify the most effective combination for accurate tumor detection.

---

## 🗂️ Dataset

| Property | Details |
|----------|---------|
| Task | Multi-class classification |
| Classes | Glioma, Meningioma, Pituitary, No Tumor |
| Input | Brain MRI images |
| Source | Publicly available MRI brain tumor dataset |

### Class Descriptions
- **Glioma** — Tumors originating in glial cells; varying malignancy levels require precise classification
- **Meningioma** — Tumors developing from the meninges; typically benign but occasionally malignant
- **Pituitary** — Tumors affecting the pituitary gland; can impact hormone regulation
- **No Tumor** — Normal brain scans; crucial baseline class for accuracy evaluation

---

## ⚙️ Methodology

### Feature Extraction Strategies

Two parallel feature extraction pipelines were implemented and compared:

**1. Frequency-Based Feature Extraction**
- Applies transformations (FFT/DCT) to capture global spectral patterns in MRI images
- Useful where spatial texture data is less accessible

**2. Intensity-Based Feature Extraction**
- Extracts pixel-level statistics and spatial texture features (mean, variance, contrast, etc.)
- Captures local spatial patterns directly from the MRI scan

### Models Evaluated
- K-Nearest Neighbors (KNN)
- Random Forest
- Decision Tree
- Support Vector Machine (SVM)
- Naïve Bayes

---

## 📊 Results

### Frequency-Based Feature Extraction

| Model | Accuracy | Precision | Recall | F1 Score |
|-------|----------|-----------|--------|----------|
| **Random Forest** | **86.42%** | 86% | 85% | 85% |
| **KNN** | **86.42%** | 86% | 85% | 85% |
| Decision Tree | 81.39% | 80% | 80% | 80% |
| SVM | 71.78% | 69% | 70% | 69% |
| Naïve Bayes | 56.98% | 55% | 57% | 53% |

### Intensity-Based Feature Extraction

| Model | Accuracy | Precision | Recall | F1 Score |
|-------|----------|-----------|--------|----------|
| **KNN** | **89.93%** | **90%** | **89%** | **89%** |
| **Random Forest** | **86.88%** | 86% | 86% | 86% |
| Decision Tree | 83.07% | 82% | 82% | 82% |
| SVM | 68.80% | 68% | 68% | 68% |
| Naïve Bayes | 54.54% | 54% | 55% | 52% |

### 🏆 Best Result
> **KNN + Intensity-Based Features → 89.93% Accuracy, 90% Precision, 89% F1 Score**

---

## 🔍 Analysis & Key Findings

**Feature Type:**
- Intensity-based features consistently outperform frequency-based features across all models
- Intensity features capture valuable spatial patterns in MRI scans that are critical for distinguishing tumor types

**Model Performance:**
- **KNN** benefits most from spatial intensity information — best overall at 89.93%
- **Random Forest** is the most robust model, maintaining strong performance on both feature types (86.42% / 86.88%)
- **Decision Tree** shows a preference for intensity features with a noticeable drop on frequency features
- **SVM** performs moderately; struggles more with frequency-based features
- **Naïve Bayes** performs weakest overall — the feature independence assumption does not hold well for image data

---

## ✅ Conclusion

- KNN and Random Forest are the top-performing models for MRI-based tumor classification
- Intensity-based feature extraction is the preferred strategy, yielding the best accuracy and F1 scores
- Frequency-based features remain a viable alternative for scenarios where spatial data is limited, especially with adaptable models like Random Forest
- Accurate automated classification directly supports faster diagnosis and better treatment planning

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=python&logoColor=white)

| Category | Tools |
|----------|-------|
| Language | Python |
| Image Processing | OpenCV, NumPy |
| ML Models | Scikit-learn (KNN, Random Forest, SVM, Decision Tree, Naïve Bayes) |
| Visualization | Matplotlib, Seaborn |
| Feature Extraction | Frequency-based (FFT/DCT), Intensity-based (pixel statistics, texture) |

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/Laasya200421/brain-tumor-detection.git
cd brain-tumor-detection

# Install dependencies
pip install -r requirements.txt

# Run feature extraction and model training
python models/train_evaluate.py
```
