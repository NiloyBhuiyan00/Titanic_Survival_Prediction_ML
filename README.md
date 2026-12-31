# Titanic Survival Prediction Using Machine Learning

## Project Overview
This project focuses on predicting the survival of passengers aboard the Titanic using Machine Learning classification algorithms.

The dataset is preprocessed, analyzed, and used to train multiple machine learning models. Different models are evaluated to identify the best-performing model.

## Objectives
- Perform data cleaning and preprocessing.
- Explore passenger data through EDA and visualization.
- Apply feature engineering.
- Train multiple Machine Learning models.
- Evaluate and compare model performance.
- Select and save the best-performing model.

## Machine Learning Algorithms
The following 8 classification algorithms were implemented:

1. Logistic Regression
2. K-Nearest Neighbors (KNN)
3. Support Vector Machine (SVM)
4. Gaussian Naive Bayes
5. Decision Tree
6. Random Forest
7. Gradient Boosting
8. XGBoost

## Model Performance

| Algorithm | Accuracy |
|---|---:|
| Logistic Regression | 78.06% |
| KNN | 77.42% |
| SVM | 80.65% |
| Naive Bayes | 77.42% |
| Decision Tree | 74.19% |
| Random Forest | 81.94% |
| Gradient Boosting | **83.23%** |
| XGBoost | 79.35% |

## Best Model

**Gradient Boosting Classifier**

- Accuracy: 83.23%
- F1-Score: 79.37%

The Gradient Boosting Classifier achieved the highest accuracy among the evaluated models and was selected as the final model.

The trained model was saved using Python Pickle for future predictions.

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Imbalanced-learn
- Pickle

## Project Workflow
1. Dataset Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Data Preprocessing
6. Model Training
7. Model Evaluation
8. Model Comparison
9. Best Model Selection
10. Model Saving

## Project Structure

```text
Titanic_Survival_Prediction_ML/
│
├── data/
│   └── titanic.csv
│
├── notebooks/
│   └── titanic_survival_prediction.ipynb
│
├── models/
│   └── model_gradient_boosting_titanic.pkl
│
├── requirements.txt
├── README.md
└── .gitignore
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/NiloyBhuiyan00/Titanic_Survival_Prediction_ML.git
```

2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook.

4. Run the notebook cells to reproduce the analysis and model training.

## Project Status
Model Development Completed.

## Author

**Niloy Bhuiyan**

GitHub: [NiloyBhuiyan00](https://github.com/NiloyBhuiyan00)
