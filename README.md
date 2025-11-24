# Breast-Cancer-Dataset-AIML-Project

🧠 Support Vector Machines (SVM) – Breast Cancer Classification

This project applies Support Vector Machines (SVM) to classify breast cancer tumors into Benign or Malignant using the breast-cancer dataset.
Both Linear SVM and RBF SVM models are implemented, evaluated, and compared.
The project also includes hyperparameter tuning and cross-validation.

📌 Project Features

✔ Load and prepare Breast Cancer Dataset
✔ Train Linear SVM
✔ Train RBF SVM with hyperparameter tuning
✔ Calculate accuracy for each model
✔ Perform 5-fold cross-validation
✔ Display best parameters from GridSearchCV
✔ (Optional) Visualize the decision boundary using two selected features

📂 Dataset

The dataset used in this project:

breast-cancer.csv

It contains features such as:

radius_mean

texture_mean

perimeter_mean

area_mean

smoothness_mean
…and many others.

Target values:

0 → Benign

1 → Malignant

🛠 Tools & Libraries Used
Library	Purpose-->
NumPy	Numerical operations

Pandas	Load & process dataset

Scikit-learn	SVM models, tuning, metrics

Matplotlib	Visualization

Google colab 	Running experiments
