# 🩺 DTS 310 – Feature Selection Techniques

A machine learning project demonstrating and comparing different feature selection techniques using the **Pima Indians Diabetes Dataset**. This project was completed as part of the **DTS 310 – Machine Learning** laboratory practical at **Miva Open University**.

## 📌 Project Objective

To apply and compare various feature selection techniques and evaluate their impact on the performance of a Logistic Regression classification model.

## 📂 Dataset

**Pima Indians Diabetes Dataset**

The dataset contains medical diagnostic information used to predict whether a patient has diabetes. It includes features such as:

- Pregnancies
- Glucose
- Blood Pressure
- Skin Thickness
- Insulin
- BMI
- Diabetes Pedigree Function
- Age
- Outcome (Target Variable)

## 🛠️ Techniques Used

- Data Preprocessing
- Min-Max Feature Scaling
- Univariate Feature Selection (SelectKBest with Chi-Square)
- Recursive Feature Elimination (RFE)
- Principal Component Analysis (PCA)
- ExtraTreesClassifier Feature Importance
- Logistic Regression Classification
- Model Performance Evaluation

## 📊 Results

The project compares Logistic Regression model performance using:

- All original features
- Features selected using SelectKBest
- Features selected using RFE

The selected features, feature importance rankings, explained variance ratios, and model accuracies are displayed within the notebook.

## 📁 Project Structure

```
DTS-310-Feature-Selection/
│── DTS_310_Feature_Selection.ipynb
│── diabetes.csv
│── requirements.txt
└── README.md
```

## 💻 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

## 🚀 How to Run

1. Clone this repository.

```bash
git clone https://github.com/Crystalisatechie/DTS-310-Feature-Selection.git
```

2. Navigate to the project directory.

```bash
cd DTS-310-Feature-Selection
```

3. Install the required packages.

```bash
pip install -r requirements.txt
```

4. Open the notebook.

```bash
jupyter notebook
```

5. Run all cells to reproduce the analysis.

## 📖 Learning Outcomes

This project demonstrates how different feature selection techniques can improve model efficiency by identifying the most informative features while maintaining strong predictive performance.

## 👩🏽‍💻 Author

**Crystalbelle Pereeware Domike**

Data Science Student, Miva Open University

GitHub: https://github.com/Crystalisatechie

LinkedIn: https://www.linkedin.com/in/pereeware-crystalbelle-domike-802391352
