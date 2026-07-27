# Student Dropout Prediction and Model Monitoring

A reproducible machine-learning project for identifying students who may be at risk of dropping out. The notebook covers data validation, preprocessing, model comparison, evaluation, artifact saving, prediction testing, and an introductory data-drift check.

The project uses synthetic student data so the workflow can be demonstrated without exposing private educational records.

## Project objective

Early identification can help institutions offer academic, financial, or counselling support before a student disengages. This project compares classification models and builds a reusable pipeline that estimates dropout risk.

The predictions are intended to support human review and student assistance. They should not be used to make automatic disciplinary or academic decisions.

## Key features

- Creates or loads a structured student dataset
- Validates the expected schema, target values, and numerical ranges
- Uses a reproducible stratified train-test split
- Handles numeric and categorical features in one preprocessing pipeline
- Compares Logistic Regression and Random Forest
- Evaluates accuracy, precision, recall, F1 score, and ROC-AUC
- Displays a confusion matrix and ROC curve
- Reviews influential model features
- Saves the complete preprocessing and prediction pipeline
- Saves metrics and schema metadata as reusable artifacts
- Reloads the saved model and tests new predictions
- Includes a basic standardized-mean-difference drift check

## Model results

The demonstration dataset contains approximately 22.5% dropout cases. Random Forest was selected as the final model based on F1 score and ROC-AUC.

| Metric | Result |
|---|---:|
| Accuracy | 77.7% |
| Precision | 50.2% |
| Recall | 55.6% |
| F1 score | 52.8% |
| ROC-AUC | 75.1% |

These results are based on synthetic data and demonstrate the workflow rather than real-world institutional performance.

## Technologies

- Python
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Joblib
- Google Colab

## Repository contents

```text
Student-Dropout-Prediction-Model-Monitoring/
├── Student_Dropout_Prediction_Model_Monitoring.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

When the notebook runs, it creates:

```text
mlops_artifacts/
├── student_dropout_pipeline.joblib
├── metrics.json
└── schema.json
```

## Run the project

1. Download or clone this repository.
2. Open `Student_Dropout_Prediction_Model_Monitoring.ipynb` in Google Colab.
3. Select **Runtime > Run all**.

The notebook creates a reproducible synthetic dataset automatically. To use another appropriately authorized dataset, upload `student_dropout.csv` with the schema described in the notebook.

## Reproducibility

- A fixed random seed is used for data generation, splitting, and model training.
- Preprocessing and classification steps are saved as one Scikit-learn pipeline.
- Metrics and input-schema information are exported with the trained model.
- The saved model is reloaded and tested before the notebook finishes.

## Responsible-use statement

Dropout risk can be influenced by sensitive social, financial, and personal factors. A real deployment would require privacy controls, fairness testing, stakeholder-reviewed thresholds, human oversight, monitoring, model versioning, and a documented retraining process.

## Author

Eric Rathod  
Master's in Artificial Intelligence student at Seneca Polytechnic
