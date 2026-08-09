# Machine Failure Prediction

## 📌 Project Overview

Machine failure prediction is a predictive-maintenance problem where operational and sensor measurements are analyzed to identify patterns associated with equipment failure.

This project performs exploratory data analysis and builds a **Random Forest classification model** to predict whether a machine is likely to experience a failure event.

## 🎯 Objectives

- Analyze machine operational and sensor data.
- Perform data preprocessing and missing-value analysis.
- Explore relationships between machine parameters and failure events.
- Visualize distributions and correlations.
- Train a Random Forest classifier.
- Evaluate the classifier using standard machine-learning metrics.
- Identify important predictive features.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Random Forest

## 📂 Project Structure

```text
machine-failure-prediction/
│
├── Machine_Failure_Prediction.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── data/
    └── README.md
```

## 🔬 Methodology

### 1. Data Preprocessing
- Loaded machine sensor data.
- Inspected data types and summary statistics.
- Checked missing values.
- Removed duplicate records.
- Filled numeric missing values using median imputation.
- Encoded categorical variables where necessary.

### 2. Exploratory Data Analysis

The notebook includes:

- Failure-distribution analysis
- Histograms
- Box plots
- Violin plots
- Correlation heatmap
- Feature-level analysis

### 3. Machine Learning

A **Random Forest Classifier** is trained using an 80/20 train-test split.

The model uses:

- 300 decision trees
- Balanced class weights
- Fixed random state for reproducibility

### 4. Model Evaluation

The model is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Classification report
- Confusion matrix

Feature importance is also analyzed to identify the operational parameters that contribute most to the model's predictions.

## 📊 Results

Run the notebook to generate the dataset-specific metrics and visualizations.

The notebook automatically produces:

- Model performance metrics
- Confusion matrix
- Top feature-importance chart
- Failure distribution
- Sensor-variable distributions

Because the results depend on the dataset used, the repository intentionally does not hard-code performance numbers.

## 📁 Dataset

Place your CSV file inside the `data/` directory before running locally.

The notebook also supports uploading a CSV directly when running in Google Colab.

For the commonly used AI4I 2020 Predictive Maintenance Dataset, the target column is usually named:

```text
Machine failure
```

If your dataset uses another target name, update the target-detection section in the notebook.

## ▶️ How to Run in Google Colab

1. Open `Machine_Failure_Prediction.ipynb` in Google Colab.
2. Run the cells from top to bottom.
3. When prompted, upload your machine-data CSV.
4. Review the generated EDA visualizations.
5. Train and evaluate the Random Forest model.

## 💻 How to Run Locally

Install dependencies:

```bash
pip install -r requirements.txt
```

Then open the notebook using Jupyter:

```bash
jupyter notebook
```

## 💡 Business Use Case

Predictive maintenance can help organizations:

- Detect abnormal machine behavior earlier.
- Reduce unexpected downtime.
- Prioritize maintenance activities.
- Identify operational factors associated with failure.
- Support data-driven maintenance planning.

## 🚀 Future Improvements

- Hyperparameter optimization with GridSearchCV or RandomizedSearchCV.
- Compare Random Forest with XGBoost, Gradient Boosting, and Logistic Regression.
- Handle severe class imbalance using advanced sampling techniques.
- Add ROC-AUC and Precision-Recall curves.
- Implement real-time sensor monitoring.
- Deploy the model through a web API or dashboard.
- Add model explainability using SHAP.

## 👨‍💻 Author

**Ganesh Gardas**

Machine Learning / Predictive Maintenance Project
