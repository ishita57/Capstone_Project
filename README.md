Capstone Project
`Python` · `Scikit-learn` · `TensorFlow` · `Keras`

A collection of three end-to-end Machine Learning and Deep Learning projects covering tabular classification, computer vision, and time-series forecasting.

\---

## Projects

### 1\. Customer Churn Prediction

**File:** `day16\_capstone.ipynb`

* **Goal:** Predict which customers are likely to leave so retention teams can act early.
* **What I did:** Removed data leakage, built preprocessing pipelines, compared 4 classification models using cross-validation, tuned a Gradient Boosting model, and chose a `0.30` threshold to catch more at-risk customers.

### 2\. CIFAR-10 Image Classification

**File:** `day20\_capstone.ipynb`

* **Goal:** Classify images across 10 categories using transfer learning.
* **What I did:** Built a baseline CNN from scratch, added data augmentation, fine-tuned a pretrained **MobileNetV2** model, and used **Grad-CAM** heatmaps to verify where the model was looking.

### 3\. Energy-Demand Forecasting

**File:** `day22\_capstone.ipynb`

* **Goal:** Forecast the next 24 hours of energy demand using the past 7 days (168 hours).
* **What I did:** Split the data chronologically to avoid leakage, compared a seasonal baseline against an **LSTM** and an **LSTM with Attention**, and evaluated predictions using MAE, RMSE, and MAPE.

\---

## Quick Overview

|Notebook|Task|Key Models|
|-|-|-|
|`day16\_capstone.ipynb`|Classification|Logistic Regression, Random Forest, SVM, Gradient Boosting|
|`day20\_capstone.ipynb`|Computer Vision|Custom CNN, MobileNetV2 (Transfer Learning)|
|`day22\_capstone.ipynb`|Forecasting|Seasonal Baseline, LSTM, LSTM + Attention|

\---

