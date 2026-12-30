# Disease Prediction from Medical Data Using Machine Learning

## Project Overview

This project uses Machine Learning classification algorithms to predict the possibility of diseases based on patients' medical and health-related information.

The system analyzes features such as age, gender, BMI, blood glucose level, HbA1c level, hypertension, heart disease, and smoking history to identify potential health risks.

Four machine learning algorithms are implemented and compared: Logistic Regression, Support Vector Machine (SVM), Random Forest, and XGBoost.

The project demonstrates how machine learning can support healthcare risk assessment through data analysis and predictive modelling.

## Objectives

- Predict diseases using structured medical datasets.
- Analyze patient health-related information.
- Apply different machine learning classification algorithms.
- Compare model performance.
- Evaluate predictions using standard classification metrics.

## Dataset Description

The project uses a Diabetes Prediction Dataset containing 100,000 patient records.

**Features include:**
- Gender
- Age
- Hypertension
- Heart Disease
- Smoking History
- BMI
- HbA1c Level
- Blood Glucose Level

**Target Variable:**
- 0 – No Diabetes
- 1 – Diabetes

## Machine Learning Algorithms

1. **Logistic Regression:** A classification algorithm used to predict the probability of disease occurrence.
2. **Support Vector Machine (SVM):** Identifies the optimal boundary between different classes.
3. **Random Forest:** Uses multiple decision trees to improve prediction performance.
4. **XGBoost:** An advanced boosting algorithm that improves predictive performance through sequential learning.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib
- Seaborn
- Google Colab / Jupyter Notebook

## Project Workflow

1. Dataset collection and loading.
2. Data cleaning and preprocessing.
3. Handling missing and duplicate values.
4. Feature selection and encoding.
5. Feature scaling.
6. Training and testing data splitting.
7. Model training using four algorithms.
8. Performance evaluation and model comparison.
9. Disease prediction for new patient data.

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- Confusion Matrix

## Installation and Execution

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Disease-Prediction-ML.git
```

### 2. Open Project Folder

```bash
cd Disease-Prediction-ML
```

### 3. Install Required Libraries

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn
```

### 4. Add Dataset

Place `diabetes_prediction_dataset.csv` in the project directory.

### 5. Run the Python File

```bash
python disease_prediction.py
```

## Project Structure

```text
Disease-Prediction-ML/
│
├── diabetes_prediction_dataset.csv
├── disease_prediction.py
├── README.md
├── requirements.txt
│
└── results/
    ├── confusion_matrix.png
    ├── model_comparison.png
    └── roc_curve.png
```

## Expected Outcome

The system predicts whether a patient belongs to the diabetes or non-diabetes category. It also compares the performance of four machine learning algorithms to identify the best-performing model.

## Future Scope

- Integration of heart disease and breast cancer datasets.
- Development of a multi-disease prediction system.
- Creation of a user-friendly web application.
- Deployment of the trained model.

## Disclaimer

This project is developed for educational and academic purposes only. Predictions are not medical diagnoses and should not replace professional medical consultation.

## Author

**Your Name**

Machine Learning Project

## License

Created for educational and learning purposes.
