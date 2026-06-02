<div align="center">

<br/>

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0a2e,50:1a1a5e,100:2d2d8e&height=200&section=header&text=Brain%20MRI%20Tumor%20Classifier&fontSize=38&fontColor=ffffff&fontAlignY=38&desc=Deep%20Learning%20%7C%20CNN%20%7C%20Medical%20Imaging&descAlignY=60&descSize=18&animation=fadeIn" width="100%"/>

<br/>

<!-- Badges Row 1 -->
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://tensorflow.org)
[![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-D00000?style=for-the-badge&logo=keras&logoColor=white)](https://keras.io)
[![OpenCV](https://img.shields.io/badge/OpenCV-Vision-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org)

<!-- Badges Row 2 -->
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![Google Colab](https://img.shields.io/badge/Google%20Colab-Ready-F9AB00?style=for-the-badge&logo=google-colab&logoColor=white)](https://colab.research.google.com)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)

<!-- Stats Badges -->
[![Models Evaluated](https://img.shields.io/badge/Models%20Evaluated-3-6366f1?style=flat-square)](.)
[![Task](https://img.shields.io/badge/Task-Binary%20Classification-ec4899?style=flat-square)](.)
[![Domain](https://img.shields.io/badge/Domain-Medical%20Imaging-14b8a6?style=flat-square)](.)
[![Status](https://img.shields.io/badge/Status-Research%20%26%20Educational-f59e0b?style=flat-square)](.)

<br/>

> **Automated detection of 🧠 brain tumors from MRI scans using Convolutional Neural Networks.**  
> A fast, reliable AI-powered second opinion for radiologists.

<br/>

---

</div>

## 📋 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Architecture](#-architecture)
- [Dataset](#-dataset)
- [Technologies](#-technologies)
- [Getting Started](#-getting-started)
- [Results](#-results)
- [Disclaimer](#-medical-disclaimer)

---

## 🔬 Overview

This project, developed by **Jayan Gupta**, focuses on the **automated classification of Brain MRI scans** using advanced Deep Learning techniques. The goal is to distinguish between brain scans that contain a **Tumor** and those that do **not**.

By leveraging **Convolutional Neural Networks (CNNs)**, the system aims to provide a fast and reliable second opinion for radiologists — potentially accelerating the diagnostic process for critical medical conditions.

```
Input MRI Scan  ──▶  Preprocessing  ──▶  CNN Model  ──▶  Tumor / No Tumor
```

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🧠 **Deep Learning Pipeline** | End-to-end implementation from data preprocessing to model evaluation |
| 🏗️ **Multiple Architectures** | Evaluation of **3 different CNN models** for performance comparison |
| 🔄 **Image Augmentation** | Techniques applied to improve generalization on smaller datasets |
| 📊 **Clear Visualization** | Tools for viewing MRI scans and understanding model predictions |
| ⚡ **Fast Inference** | Optimized pipeline for rapid scan classification |
| 📈 **Comprehensive Metrics** | Accuracy, precision, recall, F1-score, and confusion matrices |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    BRAIN MRI CLASSIFICATION PIPELINE            │
└─────────────────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────┐      ┌─────────────────┐      ┌──────────────┐
│   RAW MRI DATA  │─────▶│  PREPROCESSING  │─────▶│  AUGMENTED   │
│                 │      │  • Resize        │      │  DATASET     │
│  yes/ (tumor)  │      │  • Normalize     │      │              │
│  no/  (healthy)│      │  • Split 80/20   │      │  Flip, Zoom  │
└─────────────────┘      └─────────────────┘      │  Rotate, ...  │
                                                   └──────┬───────┘
                                                          │
                         ┌────────────────────────────────┘
                         ▼
            ┌────────────────────────┐
            │     CNN ARCHITECTURES  │
            │  ┌──────────────────┐  │
            │  │    Model A: CNN  │  │
            │  └──────────────────┘  │
            │  ┌──────────────────┐  │
            │  │    Model B: CNN  │  │
            │  └──────────────────┘  │
            │  ┌──────────────────┐  │
            │  │    Model C: CNN  │  │
            │  └──────────────────┘  │
            └──────────┬─────────────┘
                       │
                       ▼
            ┌──────────────────────┐
            │   CLASSIFICATION     │
            │   ✅ Tumor Detected  │
            │   ✅ No Tumor Found  │
            └──────────────────────┘
```

---

## 📂 Dataset

The dataset is organized into two primary categories:

```
MRI/
├── 📁 yes/          # MRI scans WITH diagnosed tumors
│   ├── Y1.jpg
│   ├── Y2.jpg
│   └── ...
│
└── 📁 no/           # Healthy brains — NO tumor detected
    ├── no1.jpg
    ├── no2.jpg
    └── ...
```

> 📌 **Google Colab Users:** Mount your Drive and point to  
> `/content/drive/MyDrive/MRI/MRI/`

### Sample Distribution

```
Tumor (yes/)  ███████████████████░░░░  ~60%
Healthy (no/) ████████████████░░░░░░░  ~40%
```

---

## 🛠️ Technologies

<div align="center">

| Category | Tools |
|---|---|
| **Language** | ![Python](https://img.shields.io/badge/-Python%203.x-3776AB?logo=python&logoColor=white&style=flat-square) |
| **Deep Learning** | ![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?logo=tensorflow&logoColor=white&style=flat-square) ![Keras](https://img.shields.io/badge/-Keras-D00000?logo=keras&logoColor=white&style=flat-square) |
| **Image Processing** | ![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?logo=opencv&logoColor=white&style=flat-square) ![PIL](https://img.shields.io/badge/-Pillow-blue?style=flat-square) |
| **Visualization** | ![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557c?style=flat-square) ![Seaborn](https://img.shields.io/badge/-Seaborn-4c72b0?style=flat-square) |
| **ML Utilities** | ![Scikit-learn](https://img.shields.io/badge/-Scikit--Learn-F7931E?logo=scikit-learn&logoColor=white&style=flat-square) |
| **Notebook** | ![Jupyter](https://img.shields.io/badge/-Jupyter-F37626?logo=jupyter&logoColor=white&style=flat-square) ![Colab](https://img.shields.io/badge/-Google%20Colab-F9AB00?logo=google-colab&logoColor=white&style=flat-square) |

</div>

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/brain-mri-tumor-classifier.git
cd brain-mri-tumor-classifier
```

### 2. Install Dependencies

```bash
pip install tensorflow numpy pandas matplotlib seaborn \
            opencv-python pillow scikit-learn
```

Or install from requirements (recommended):

```bash
pip install -r requirements.txt
```

### 3. Prepare the Dataset

```
Place your MRI dataset in the following structure:
MRI/
  ├── yes/   ← tumor scans
  └── no/    ← healthy scans
```

### 4. Run the Notebook

```bash
jupyter notebook Jayan_Gupta_project.ipynb
```

> 🌐 **Or open directly in Google Colab** — just mount your Drive and run all cells.

---

## 📊 Results

Three CNN architectures were trained and evaluated. Key metrics include:

| Metric | Description |
|---|---|
| **Accuracy** | Overall correct predictions |
| **Precision** | Positive predictive value |
| **Recall** | Sensitivity — catches true tumors |
| **F1-Score** | Harmonic mean of precision & recall |
| **AUC-ROC** | Area under the receiver operating curve |

> 📄 Detailed results and confusion matrices are available inside the notebook.

---

## 🧑‍💻 Author

<div align="center">

<br/>

**Jayan Gupta**

[![GitHub](https://img.shields.io/badge/GitHub-JayanGupta-181717?style=for-the-badge&logo=github)](https://github.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com)

*Created with care 💙*

</div>

---

## ⚕️ Medical Disclaimer

> **⚠️ Important Notice**
>
> This tool is intended for **research and educational purposes only.**  
> It should **not** be used as a primary diagnostic tool.  
> Always consult with a **qualified medical professional** for any health concerns.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2d2d8e,50:1a1a5e,100:0a0a2e&height=120&section=footer" width="100%"/>

*⭐ If this project helped you, consider giving it a star!*

</div>
