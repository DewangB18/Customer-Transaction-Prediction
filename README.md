# Customer Transaction Prediction | Machine Learning Project

## Project Overview

The **Customer Transaction Prediction** project is a binary classification Machine Learning project designed to predict whether a customer will make a specific transaction based on historical customer data.

The project uses anonymized numerical features to identify patterns associated with transaction behavior. It applies a complete Machine Learning workflow, including data preprocessing, exploratory analysis, model training, model optimization, evaluation, feature importance analysis, and deployment preparation through a Streamlit web application.

The objective is to build a reliable predictive system that can classify potential transactions into two categories:

- **Class 0:** Customer is not predicted to make the target transaction.
- **Class 1:** Customer is predicted to make the target transaction.

This project demonstrates an end-to-end Machine Learning workflow suitable for real-world Data Science applications.

---

## Project Objectives

- Understand customer transaction patterns using data analysis.
- Perform Exploratory Data Analysis (EDA).
- Analyze class imbalance in the target variable.
- Prepare data for Machine Learning models.
- Train and compare multiple classification models.
- Perform hyperparameter tuning and cross-validation.
- Optimize the prediction threshold.
- Evaluate model performance using classification metrics.
- Analyze feature importance and model explainability.
- Build a prediction system for new customer data.
- Develop an interactive Streamlit application.
- Prepare the project for GitHub and professional placement interviews.

---

## Dataset Description

The dataset contains customer transaction information with anonymized numerical features.

| Column | Description |
|---|---|
| `ID_code` | Unique identifier for each customer record |
| `target` | Binary target variable representing transaction outcome |
| `var_0` – `var_199` | Anonymized numerical input features |

### Dataset Characteristics

- Binary classification problem.
- 200 numerical predictive features.
- An identifier column.
- One target column.
- An imbalanced target distribution.
- Anonymous feature names.

The anonymized features do not have publicly defined business meanings in this project. Therefore, feature importance is interpreted based on predictive contribution rather than assumed real-world meaning.

---

## Technologies and Tools Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Seaborn | Exploratory visualization |
| Scikit-learn | Machine Learning and model evaluation |
| SHAP | Model explainability |
| Joblib / Pickle | Model serialization |
| Streamlit | Web application development |
| Jupyter Notebook / Google Colab | Development environment |

---

## Machine Learning Workflow

### Step 1 – Data Loading and Project Setup

- Imported the dataset.
- Installed and configured required libraries.
- Loaded the CSV dataset.
- Verified dataset dimensions and structure.
- Identified the target variable and feature columns.

### Step 2 – Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand the dataset.

- Dataset shape and data types.
- Statistical summary.
- Missing value analysis.
- Duplicate record analysis.
- Target class distribution.
- Numerical feature distributions.
- Correlation analysis.
- Feature-level exploration.

### Step 3 – Data Quality and Statistical Analysis

- Checked missing values.
- Examined duplicate records.
- Investigated numerical feature characteristics.
- Analyzed feature distributions.
- Examined target class imbalance.
- Identified data quality concerns.

### Step 4 – Data Preprocessing and Feature Preparation

- Separated target variable from predictive features.
- Removed identifier columns from model inputs.
- Prepared numerical feature matrix.
- Applied appropriate preprocessing where required by the models.
- Prepared data for leakage-free model training.

### Step 5 – Train-Test Split

- Split the dataset into training and testing subsets.
- Used stratified splitting to preserve target class proportions.
- Created a validation strategy for model selection and threshold optimization.
- Ensured the test data was not used for model tuning.

### Step 6 – Baseline Machine Learning Models

Trained baseline classification models to establish initial performance.

Models explored included:

- Logistic Regression.
- Random Forest Classifier.

Evaluated the models using classification metrics and considered the impact of class imbalance.

### Step 7 – Advanced Machine Learning Model Training

Performed advanced model training and comparison.

- Trained optimized classification models.
- Compared model performance.
- Used suitable metrics for imbalanced classification.
- Evaluated model performance beyond simple accuracy.
- Identified promising models for optimization.

### Step 8 – Hyperparameter Tuning and Model Optimization

Applied hyperparameter tuning to improve model performance.

- RandomizedSearchCV.
- Cross-validation.
- Hyperparameter optimization.
- Model selection using suitable performance metrics.
- Optimized model evaluation.
- Prediction threshold analysis.

Hyperparameter tuning was used to identify a better model configuration while minimizing unnecessary computational expense.

### Step 9 – Feature Importance and Model Explainability

Analyzed feature importance to understand which features contributed most to the model's predictions.

Methods used:

- Native model feature importance.
- SHAP (SHapley Additive exPlanations).
- Feature importance ranking.
- Model explainability analysis.

The feature importance analysis provides insights into which numerical features are most influential in the model's predictions.

### Step 10 – Advanced Model Evaluation and Prediction System

Developed a prediction pipeline using the trained Machine Learning model.

- Final optimized model selection.
- Prediction probability generation.
- Custom classification threshold.
- Prediction system development.
- Model serialization.
- Feature list serialization.
- Metadata generation.
- Deployment preparation.

The project uses an optimized decision threshold selected using validation data rather than automatically relying on the default 0.50 threshold.

### Step 11 – Streamlit Application

Developed an interactive application using Streamlit.

The application provides the following functionalities:

- Home page.
- Single customer prediction.
- Batch customer prediction.
- Model performance display.
- Feature importance visualization.
- Prediction probability.
- Classification output.
- CSV upload.
- CSV download of predictions.

The application allows users to interact with the trained Machine Learning model without directly executing notebook code.

---

## Model Evaluation Metrics

The project evaluates classification performance using multiple metrics.

| Metric | Purpose |
|---|---|
| Accuracy | Overall percentage of correctly classified observations |
| Precision | Proportion of predicted positive cases that are actual positive cases |
| Recall | Proportion of actual positive cases successfully identified |
| F1-Score | Balance between precision and recall |
| ROC-AUC | Measures the model's ability to distinguish between classes |
| PR-AUC / Average Precision | Evaluates performance on imbalanced classification |
| Confusion Matrix | Displays correct and incorrect classification outcomes |

### Why Accuracy Is Not Enough

In an imbalanced transaction dataset, the model can achieve high accuracy by predominantly predicting the majority class.

Therefore, precision, recall, F1-score, ROC-AUC, and Average Precision are considered alongside accuracy.

The final model should be evaluated based on its ability to identify positive transaction cases and the trade-off between false positives and false negatives.

---

## Model Optimization Strategy

The project uses a structured model optimization process.

1. Train baseline models.
2. Evaluate baseline performance.
3. Compare classification metrics.
4. Apply hyperparameter tuning.
5. Perform cross-validation.
6. Select an optimized model.
7. Evaluate the model using validation data.
8. Optimize the classification threshold.
9. Analyze model explainability.
10. Save the final model for deployment.

The final decision threshold is selected based on validation performance, helping the model adapt to the class imbalance and the desired balance between precision and recall.

---

## Project Results

The final model performance should be reported using the actual results obtained from the completed notebook.

| Evaluation Metric | Final Model Result |
|---|---|
| Accuracy | Add your actual result |
| Precision | Add your actual result |
| Recall | Add your actual result |
| F1-Score | Add your actual result |
| ROC-AUC | Add your actual result |
| Average Precision / PR-AUC | Add your actual result |
| Optimized Threshold | Add your actual result |

**Note:** The above table is a reporting template. Actual values should be copied from the final model evaluation output.

### Key Project Findings

- The target variable presents an imbalanced classification challenge.
- Accuracy alone is insufficient for evaluating transaction prediction.
- Hyperparameter tuning helps improve model configuration.
- Threshold optimization allows the classification decision to be adjusted based on validation performance.
- Feature importance helps identify the most predictive anonymized variables.
- SHAP analysis supports model explainability.
- The trained model can be integrated into a user-facing prediction application.

---

## Streamlit Application Features

### 1. Home

Displays project information and the purpose of the Customer Transaction Prediction system.

### 2. Single Prediction

Users can upload a CSV file containing one customer record with the required predictive features.

The application generates a transaction prediction and prediction probability.

### 3. Batch Prediction

Users can upload a CSV file containing multiple customer records.

The application generates predictions for all eligible records and allows the user to download the output CSV file.

### 4. Model Performance

Displays available model evaluation metrics.

### 5. Feature Importance

Displays available feature importance information to help understand model behavior.

---

## Project Directory Structure

```text
customer_transaction_project/
│
├── app.py
├── requirements.txt
│
├── customer_transaction_model.pkl
├── customer_transaction_features.pkl
├── customer_transaction_threshold.pkl
├── customer_transaction_model_name.pkl
├── customer_transaction_metadata.json
│
├── step9_native_feature_importance.csv
├── step9_shap_feature_importance.csv
│
├── README.md
└── .gitignore
```

---

## Installation and Setup

### Step 1 – Clone the Repository

```bash
git clone https://github.com/yourusername/customer-transaction-prediction.git
```

### Step 2 – Navigate to the Project Directory

```bash
cd customer_transaction_project
```

### Step 3 – Create a Virtual Environment

```bash
python -m venv .venv
```

### Step 4 – Activate the Virtual Environment

**Windows:**

```bash
.venv\Scripts\activate
```

### Step 5 – Install Required Libraries

```bash
python -m pip install --upgrade pip
```

```bash
python -m pip install -r requirements.txt
```

### Step 6 – Run the Streamlit Application

```bash
python -m streamlit run app.py
```

### Step 7 – Open the Application

Open the following URL in your browser:

```text
http://localhost:8501
```

---

## Requirements

The `requirements.txt` file contains the primary application dependencies:

```text
streamlit
pandas
numpy
scikit-learn
```

The application also depends on the serialized model artifacts generated during model development.

**Important:** The saved model files should be used with compatible library versions. Model artifacts saved using Scikit-learn are not guaranteed to work across different Scikit-learn versions.

---

## Input Data Requirements

The uploaded prediction CSV must contain all 200 required predictive feature columns:

```text
var_0, var_1, var_2, ..., var_199
```

The application may accept an optional `ID_code` column, depending on its implemented validation logic, but it should not be used as a predictive feature.

For batch prediction, each row represents a customer record.

The application is designed to return predicted classifications and prediction probabilities for uploaded records.

---

## Model Artifacts

The project saves the trained model and supporting files for application deployment.

| File | Description |
|---|---|
| `customer_transaction_model.pkl` | Serialized trained Machine Learning model |
| `customer_transaction_features.pkl` | Required feature names and feature ordering |
| `customer_transaction_threshold.pkl` | Optimized classification threshold |
| `customer_transaction_model_name.pkl` | Selected model name |
| `customer_transaction_metadata.json` | Model and deployment metadata |
| `step9_native_feature_importance.csv` | Native model feature importance results |
| `step9_shap_feature_importance.csv` | SHAP feature importance results |

---

## Applications of Customer Transaction Prediction

This type of classification system can support applications such as:

- Customer behavior prediction.
- Transaction propensity modeling.
- Marketing campaign targeting.
- Customer segmentation support.
- Business decision support.
- Predictive analytics.
- Customer engagement analysis.

The model developed in this project is an educational predictive system using anonymized features. It is not a production financial transaction approval or fraud detection system.

---

## Limitations

- The features are anonymized and their real-world interpretations are unknown.
- Model performance depends on the quality and representativeness of the training data.
- Class imbalance can affect model predictions.
- Threshold optimization may change the trade-off between precision and recall.
- Model performance may deteriorate if the data distribution changes.
- Model explainability does not establish causal relationships.
- The application requires compatible model and library versions.
- The model should be validated on relevant real-world data before production use.

---

## Future Improvements

- Add a more comprehensive model monitoring system.
- Perform drift detection.
- Implement automated model retraining.
- Add interactive model performance dashboards.
- Add prediction confidence and uncertainty analysis.
- Improve input validation and error handling.
- Deploy the application to a cloud platform.
- Implement a REST API using FastAPI.
- Integrate automated CI/CD pipelines.
- Improve explainability using additional SHAP visualizations.

---

## Conclusion

The Customer Transaction Prediction project demonstrates an end-to-end Machine Learning solution for binary classification using anonymized numerical customer data.

The project covers data exploration, preprocessing, model development, model comparison, hyperparameter tuning, advanced evaluation, feature importance analysis, SHAP explainability, model serialization, and application development.

The final prediction system integrates a trained Machine Learning model with an interactive Streamlit interface, enabling users to generate single-record and batch predictions.

This project demonstrates practical skills in Python, Data Science, Machine Learning, model optimization, evaluation, explainability, and deployment preparation.

---

Skills demonstrated:

- Python
- Data Analysis
- Exploratory Data Analysis
- Machine Learning
- Classification
- Hyperparameter Tuning
- Cross-Validation
- Model Evaluation
- Feature Engineering and Preprocessing
- SHAP Explainability
- Streamlit
- Model Deployment Preparation

---

*This project was developed for Data Science and Machine Learning learning, portfolio development, and placement preparation.*
