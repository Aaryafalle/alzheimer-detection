# 🧠 Alzheimer's Disease Detection using Deep Learning

This project aims to classify brain MRI images into different stages of Alzheimer's Disease using **Convolutional Neural Networks (CNN)**.

The dataset used is from **Kaggle**, containing four classes of images:
- 🟢 **Non Demented**
- 🟡 **Very Mild Demented**
- 🟠 **Mild Demented**
- 🔴 **Moderate Demented**

---

## 🚀 Project Goal

To develop a deep learning model that can:
- Accurately predict the stage of Alzheimer's from MRI scans.
- Evaluate performance using metrics like accuracy and confusion matrix.
- Optionally provide a simple **Streamlit web app** for predictions.

---

## 📁 Dataset

- **Source:** [Kaggle - Alzheimer's Dataset](https://www.kaggle.com/tourist55/alzheimers-dataset-4-class-of-images)
- Contains ~5,000 brain MRI images across 4 categories.

---


## 🛠️ Project Prerequisites

You should have Python installed (3.7 or later). Recommended environments:
- Anaconda / Jupyter Notebook
- VS Code / PyCharm
- Google Colab (GPU support available)

### 🔧 Required Libraries

Install the libraries using pip:

```bash
pip install numpy pandas matplotlib seaborn opencv-python Pillow tensorflow scikit-learn streamlit
```

| Function                 | Library                   |
| ------------------------ | ------------------------- |
| Numerical Computation    | `numpy`, `pandas`         |
| Image Preprocessing      | `opencv-python`, `Pillow` |
| Data Visualization       | `matplotlib`, `seaborn`   |
| Machine Learning         | `scikit-learn`            |
| Deep Learning            | `tensorflow`, `keras`     |
| Web Interface (Optional) | `streamlit`               |


### 🌐 Streamlit Web App (Optional)
We provide an optional web interface using Streamlit.

To run:
```bash
cd app
streamlit run app.py
```

Features:
-Upload an MRI image

-View prediction result

-Clean UI using Python and TensorFlow

### ⚠️ Disclaimer
This is a student/academic project and not intended for real medical diagnosis.

### 👥 Team Members
Shriniwasan Thevar

Aarya R. Falle

