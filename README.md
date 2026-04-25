# Brain MRI Tumor Classification

![MRI Classification UI](file:///C:/Users/GFG19785/.gemini/antigravity/brain/41c8a0a2-4d2c-481e-8b61-c64a06f7d7c4/mri_classification_ui_1777048809566.png)

## Overview
This project, developed by **Jayan Gupta**, focuses on the automated classification of Brain MRI scans using advanced Deep Learning techniques. The goal is to distinguish between brain scans that contain a **Tumor** and those that do **not**. 

By leveraging Convolutional Neural Networks (CNNs), the project aims to provide a fast and reliable second opinion for radiologists, potentially speeding up the diagnostic process for critical medical conditions.

## Key Features
- **Deep Learning Pipeline:** End-to-end implementation from data preprocessing to model evaluation.
- **Multiple Architectures:** Evaluation of 3 different deep learning models to compare performance and accuracy.
- **Image Augmentation:** Techniques used to improve model generalization and handle smaller datasets.
- **Clear Visualization:** Tools for viewing MRI scans and understanding model predictions.

## Dataset Structure
The dataset is organized into two primary categories:
- `yes/`: MRI scans containing diagnosed brain tumors.
- `no/`: MRI scans of healthy brains with no tumor detected.

*Note: For Google Colab users, the data is expected to be mounted from Google Drive at `/content/drive/MyDrive/MRI/MRI/`.*

## Technologies Used
- **Python 3.x**
- **TensorFlow / Keras** (Deep Learning Framework)
- **OpenCV & PIL** (Image Processing)
- **Matplotlib & Seaborn** (Data Visualization)
- **Scikit-learn** (Metrics and Data Splitting)

## Getting Started
1. **Clone the Repository:**
   ```bash
   git clone [repository-url]
   ```
2. **Install Dependencies:**
   ```bash
   pip install tensorflow numpy pandas matplotlib seaborn opencv-python pillow scikit-learn
   ```
3. **Run the Notebook:**
   Open `Jayan_Gupta_project.ipynb` in Jupyter Notebook or Google Colab and follow the cell execution sequence.

## Medical Disclaimer
*This tool is intended for research and educational purposes only. It should not be used as a primary diagnostic tool. Always consult with a qualified medical professional for health concerns.*

---
*Created with care by Jayan Gupta*
