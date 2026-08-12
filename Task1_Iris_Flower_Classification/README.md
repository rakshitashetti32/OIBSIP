# Iris Flower Classification

## 📌 Project Overview

This project was completed as part of the **Oasis Infobyte Data Science Internship (OIBSIP)**.

The objective of this project is to build a machine learning classification model that predicts the species of an iris flower based on its physical measurements.

The three iris species considered in this project are:

* Setosa
* Versicolor
* Virginica

Two different machine learning classification algorithms were trained and evaluated to identify the better-performing model.

---

## 🎯 Objective

The main objectives of this project are:

* Explore and understand the Iris dataset.
* Perform Exploratory Data Analysis (EDA).
* Visualize the relationships between different features.
* Identify the most discriminative features.
* Split the dataset into training and testing sets.
* Train two different classification models.
* Evaluate the models using multiple classification metrics.
* Compare the model performances.
* Select the best-performing model.

---

## 📊 Dataset

The Iris dataset is a built-in dataset available through **Scikit-learn**, so no external dataset download was required.

The dataset contains:

* **150 samples**
* **4 numerical features**
* **3 target classes**

### Features

| Feature      | Description                        |
| ------------ | ---------------------------------- |
| Sepal Length | Length of the sepal in centimeters |
| Sepal Width  | Width of the sepal in centimeters  |
| Petal Length | Length of the petal in centimeters |
| Petal Width  | Width of the petal in centimeters  |

### Target Classes

* Setosa
* Versicolor
* Virginica

The dataset was loaded using:

```python
from sklearn.datasets import load_iris

iris = load_iris()
```

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook
* VS Code

---

## 🔍 Exploratory Data Analysis

The following EDA steps were performed:

* Dataset shape inspection
* Data type inspection
* Missing value detection
* Descriptive statistical analysis
* Species distribution analysis

The dataset contains no missing values, and each species has an equal number of samples.

---

## 📈 Data Visualization

The following visualizations were created:

### 1. Pairplot

A pairplot was used to visualize relationships between the four numerical features and observe how the three iris species are distributed.

The analysis showed that **petal length and petal width provide stronger separation between the species** compared with the sepal measurements.

### 2. Boxplots

Boxplots were used to examine the distribution, spread, and potential outliers of the numerical features.

---

## 🔬 Feature Analysis

Based on the visual analysis, **petal length and petal width appear to be the most discriminative features** for distinguishing the three iris species.

Setosa shows particularly clear separation from Versicolor and Virginica, while some overlap exists between Versicolor and Virginica.

---

## 🤖 Machine Learning Models

Two classification algorithms were trained:

### 1. Logistic Regression

Logistic Regression was used as the first classification model to predict the species based on the flower measurements.

### 2. Random Forest Classifier

Random Forest was used as the second classification model. It combines multiple decision trees to make predictions.

---

## 📋 Train/Test Split

The dataset was divided into:

* **80% training data**
* **20% testing data**

`random_state=42` was used to ensure reproducibility, and stratified splitting was used to maintain the class distribution.

---

## 📊 Model Evaluation

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix

### Model Comparison

| Model               |        Accuracy |       Precision |          Recall |        F1-Score |
| ------------------- | --------------: | --------------: | --------------: | --------------: |
| Logistic Regression | **[ADD VALUE]** | **[ADD VALUE]** | **[ADD VALUE]** | **[ADD VALUE]** |
| Random Forest       | **[ADD VALUE]** | **[ADD VALUE]** | **[ADD VALUE]** | **[ADD VALUE]** |

> **Note:** Replace the values above with the actual results obtained from the Jupyter Notebook.

---

## 🏆 Best Performing Model

Based on the evaluation results, **[ADD BEST MODEL NAME]** was selected as the best-performing model.

The model was selected based on its overall performance across accuracy, precision, recall, and F1-score on the test dataset.

---

## 💡 Key Findings

* The Iris dataset contains 150 samples belonging to three species.
* The dataset contains no missing values.
* Petal length and petal width provide strong discrimination between the species.
* Setosa is relatively easy to distinguish from the other two species.
* Logistic Regression and Random Forest were both effective classification models for this dataset.
* The model with the strongest overall evaluation performance was selected as the final model.

---

## 📁 Project Structure

```text
Task1_Iris_Flower_Classification/
│
├── Rakshita_Task1.ipynb
├── README.md
│
└── images/
    ├── pairplot.png
    ├── boxplot.png
    ├── confusion_matrix_lr.png
    ├── confusion_matrix_rf.png
    └── model_comparison.png
```

---

## ▶️ How to Run the Project

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

### 2. Open the project in VS Code

Open the project folder in VS Code and launch the Jupyter Notebook:

```text
Rakshita_Task1.ipynb
```

### 3. Install required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 4. Run the notebook

Run the notebook cells from beginning to end to reproduce the analysis, visualizations, model training, and evaluation results.

---

## 📚 References

* Scikit-learn Iris Dataset Documentation
* Scikit-learn Machine Learning Documentation
* Pandas Documentation
* Matplotlib Documentation
* Seaborn Documentation

---

## 👩‍💻 Internship

**Organization:** Oasis Infobyte
**Program:** OIBSIP – Data Science Internship
**Task:** Task 1 – Iris Flower Classification

---

## 📌 Conclusion

This project demonstrates a complete machine learning classification workflow, starting from dataset exploration and visualization through model training, evaluation, comparison, and selection of the best-performing classifier.
