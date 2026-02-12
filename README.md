# AI & ML Internship – Task 15  
## End-to-End Machine Learning Pipeline using Titanic Dataset

---

### 📌 Project Overview

This project demonstrates how to build a complete end-to-end machine learning
pipeline using the Titanic dataset. Instead of manually performing preprocessing
and model training step by step, everything is combined into a single structured
workflow using Scikit-learn’s Pipeline and ColumnTransformer.

The objective of this task is to ensure clean preprocessing, avoid data leakage,
and make the workflow production-ready.

---

### 📊 Dataset

- **Dataset Name:** Titanic – Machine Learning from Disaster  
- **Source:** Kaggle  
  https://www.kaggle.com/datasets/c/titanic  
- **File Used:** `train.csv`

The dataset contains passenger details such as class, age, gender, fare,
and survival status. The goal is to predict whether a passenger survived.

---

### 🎯 Problem Statement

Build a machine learning pipeline that:

- Handles missing values
- Performs scaling and encoding
- Trains a classification model
- Evaluates performance using proper metrics
- Saves the final pipeline model

---

### 🛠 Tools & Technologies Used

- Python
- Pandas & NumPy
- Scikit-learn
- Matplotlib & Seaborn
- Jupyter Notebook / VS Code

---

### 🔄 Workflow

1. Loaded the Titanic dataset
2. Selected relevant features
3. Identified numerical and categorical columns
4. Built separate preprocessing pipelines:
   - Numerical features → Imputation + Scaling
   - Categorical features → Imputation + One-Hot Encoding
5. Combined preprocessing using ColumnTransformer
6. Integrated preprocessing and model into a single Pipeline
7. Split data into training and testing sets
8. Trained a Random Forest classifier
9. Evaluated performance using:
   - Accuracy
   - Precision
   - Recall
   - F1-score
10. Saved the complete trained pipeline for reuse

---

### 📈 Model Evaluation

The model was evaluated using multiple metrics to get a balanced understanding
of performance:

- **Accuracy** – Overall correctness of predictions
- **Precision** – How many predicted survivors were correct
- **Recall** – How many actual survivors were correctly identified
- **F1 Score** – Balanced measure of precision and recall

Performance visualization was done using bar charts and correlation analysis.

---

### 🔐 Why Use a Pipeline?

Using a pipeline ensures:

- Consistent preprocessing during training and testing
- Prevention of data leakage
- Cleaner and more maintainable code
- Easier deployment in production environments

Instead of managing preprocessing and model separately, the pipeline keeps
everything organized in one object.

---

### 💾 Model Saving

The complete trained pipeline (including preprocessing steps and model)
was saved using:

