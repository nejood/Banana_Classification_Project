# 🍌 Banana Classification Using Multi-Feature Fusion & Stacked Ensemble
**Course:** CCDS 673 — Multimedia Data Analysis  
**Project:** Image Processing Project  
**Supervised by:** Prof. Sahar Sabbeh  
**Students:**  
- Nujud Alghamdi — 2300450  
- Ghofran Al Ahmadi — 2400329  
- Amjad Al Bishri — 2400331  

---

## 📌 Project Overview
This project builds a classical computer vision pipeline for classifying banana images into different categories using feature-level fusion and a stacked ensemble machine learning model.

---

## 🧱 Pipeline Architecture

### 1. Data Loading & Setup
- Import libraries
- Download dataset
- Index images

### 2. Visualization
- Random image sampling
- Class distributions

### 3. Multi-Feature Fusion
- Color (HSV H-channel + Lab L-channel)
- Texture (GLCM, LBP)
- Shape (ORB descriptors)

### 4. Model Training
Base learners:
- SVM  
- Random Forest  
- KNN  

Meta-learner:
- Logistic Regression

### 5. Evaluation
- Accuracy
- F1-score
- Confusion Matrix

---

## 📂 Project Structure
```
project/
│── notebook.ipynb
│── README.md
└── data/
```

---

## ▶️ How to Run
1. Open Colab
2. Install dependencies
3. Download dataset with kagglehub
4. Run notebook sequentially
