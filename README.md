Credit Card Fraud Detection Using Machine Learning
A Machine Learning Project by Jaden Julius Mascarenhas, Kingston University London

📖 Overview
This project focuses on detecting fraudulent credit card transactions using machine learning techniques.
The dataset is highly imbalanced, with fraud representing only 0.17% of all transactions, making this a challenging real‑world anomaly detection problem.

To address this, the project implements:

Random Forest Classifier (primary model)

Logistic Regression (baseline comparison)

Class weighting for imbalance

Hyperparameter tuning using RandomizedSearchCV

Threshold adjustment to improve recall

Evaluation using ROC, PR curves, confusion matrix, and F1 score

The final model achieves strong recall and stable performance, making it suitable for fraud‑detection environments where missing a fraud case is more costly than raising a false alert.

🎯 Project Aim
To develop, evaluate, and optimise a machine learning model capable of accurately detecting fraudulent credit card transactions while handling extreme class imbalance.

🧠 Key Features
End‑to‑end ML pipeline (preprocessing → training → evaluation)

Stratified train/validation/test split

StandardScaler for Logistic Regression

Class‑weighted Random Forest

Hyperparameter tuning

Threshold tuning (0.5 → 0.3 → 0.2)

Feature importance analysis

Comprehensive visualisations (ROC, PR, confusion matrix)

📂 Dataset
Source: Kaggle – Credit Card Fraud Detection Dataset (2018)

284,807 transactions

30 anonymised PCA‑transformed features + Time + Amount

Target variable:

0 = Legitimate

1 = Fraud

⚙️ Model Development Workflow
1. Data Preprocessing
Checked missing values

Analysed class imbalance

Generated correlation heatmap

Scaled features for Logistic Regression

2. Handling Imbalance
Used class_weight='balanced' to penalise misclassification of minority class.

3. Baseline Models
Logistic Regression

High recall but extremely low precision

Useful as a benchmark

Baseline Random Forest

Strong accuracy and precision

Needed tuning to improve recall

4. Hyperparameter Tuning| Parameter | Best Value |

| Parameter          | Best Value |
|-------------------|------------|
| n_estimators       | 100        |
| max_depth          | 10         |
| min_samples_split  | 5          |
| min_samples_leaf   | 1          |


Used RandomizedSearchCV to optimise:

| Parameter          | Best Value |
|-------------------|------------|
| n_estimators       | 100        |
| max_depth          | 10         |
| min_samples_split  | 5          |
| min_samples_leaf   | 1          |



5. Threshold Adjustment
Lowering threshold increases recall (detects more fraud):

| Threshold | Precision | Recall | F1 Score |
|----------|-----------|--------|----------|
| 0.5      | 0.7971    | 0.7432 | 0.7692   |
| 0.3      | 0.6122    | 0.8108 | 0.6977   |
| 0.2      | 0.4697    | 0.8378 | 0.6019   |


Chosen threshold: 0.3 (best balance)

📊 Final Test Performance (Threshold = 0.3)

| Metric     | Score   |
|------------|---------|
| Accuracy   | 0.99899 |
| Precision  | 0.66667 |
| Recall     | 0.83784 |
| F1 Score   | 0.74251 |
| ROC AUC    | 0.9733  |
| PR AUC     | 0.7975  |


| Model Version          | Precision | Recall | F1 Score |
|------------------------|-----------|--------|----------|
| Logistic Regression     | 0.0671    | 0.8784 | 0.1246   |
| Baseline RF            | 0.9811    | 0.7027 | 0.8189   |
| Tuned RF (0.5 thr)     | 0.7971    | 0.7432 | 0.7692   |
| Tuned RF (0.3 thr)     | 0.6122    | 0.8108 | 0.6977   |
| Final Test (0.3 thr)   | 0.6667    | 0.8378 | 0.7425   |


The model successfully detects most fraudulent transactions while keeping false positives manageable.

📈 Visualisations
The project includes:

Class distribution plot

Correlation heatmap

Confusion matrix

ROC curve

Precision–Recall curve

Top 15 feature importance chart

These help interpret model behaviour and performance.

🧩 Technologies Used
Python

Pandas, NumPy

Scikit‑learn

Matplotlib, Seaborn

Google Colab

📌 Conclusion
This project demonstrates that a tuned Random Forest model, combined with class weighting and threshold adjustment, can effectively detect fraudulent credit card transactions in a highly imbalanced dataset.

The model generalises well, maintains strong recall, and provides a practical foundation for real‑world fraud detection systems.

Future improvements may include:

Cost‑sensitive learning

Isolation Forest / Autoencoders

Ensemble stacking

Real‑time detection pipelines

👤 Author
Jaden Julius Mascarenhas
