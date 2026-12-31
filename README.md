# Machine Learning Journey — Day 1 to Day 12

## Titanic Survival Prediction Project

A hands-on Machine Learning project documenting my learning journey from understanding raw data to training, evaluating, and improving a classification model using Python and Scikit-learn.

The goal is not just to build a model, but to understand **how machine learning works, why each step matters, and how to evaluate performance on unseen data.**

## Project Overview

- **Project type:** Binary Classification
- **Dataset:** Titanic Passenger Dataset
- **Target variable:** `survived`
- **Primary model:** Logistic Regression
- **Language:** Python
- **Environment:** Jupyter Notebook / Google Colab

The model learns patterns from passenger information to estimate the probability of survival.

## Learning Roadmap

| Day | Topic | Key Learning |
|---|---|---|
| Day 1 | Data Understanding | Dataset structure, data types, missing values, duplicates |
| Day 2 | Exploratory Data Analysis (EDA) | Univariate, bivariate and multivariate analysis |
| Day 3 | Feature Engineering | Creating useful features and handling outliers |
| Day 4 | Project Dataset Preparation | Selecting appropriate features and preparing the dataset |
| Day 5 | Data Preprocessing | Imputation, One-Hot Encoding and StandardScaler |
| Day 6 | Train-Test Split | Reproducible splitting, stratification and data leakage |
| Day 7 | Logistic Regression Pipeline | Building a complete classification pipeline |
| Day 8 | Model Evaluation | Accuracy, precision, recall, F1-score, ROC-AUC and log loss |
| Day 9 | Understanding Predictions | Predicted probabilities, class labels, coefficients and intercept |
| Day 10 | How a Model Learns | Weights, bias, loss, optimization, training and inference |
| Day 11 | Regularization Experiment | Comparing Logistic Regression with different values of `C` |
| Day 12 | Underfitting and Overfitting | Model complexity, validation and generalization |

## Technologies Used

- **Python** — Core programming language
- **Pandas** — Data manipulation and analysis
- **NumPy** — Numerical operations
- **Matplotlib** — Data visualization
- **Seaborn** — Statistical visualization
- **Scikit-learn** — Preprocessing, pipelines, model training and evaluation
- **Jupyter Notebook** — Interactive development and experimentation

## Project Workflow

1. Load and inspect the Titanic dataset.
2. Analyze missing values, duplicates and data types.
3. Explore survival patterns through visualizations.
4. Engineer useful features such as family size and fare per person.
5. Separate features (`X`) from the target (`y`).
6. Split the data into training and testing sets.
7. Build a preprocessing pipeline for numerical and categorical features.
8. Train a Logistic Regression classifier.
9. Evaluate predictions using classification metrics and log loss.
10. Experiment with regularization and study underfitting, overfitting and generalization.

## Key Machine Learning Concepts

### 1. Data Preprocessing

Numerical features are processed using median imputation and standard scaling. Categorical features are handled using most-frequent imputation and One-Hot Encoding.

Scikit-learn pipelines help apply the same transformations consistently during training and prediction.

### 2. Train-Test Split and Data Leakage

The dataset is divided into training and testing portions. Preprocessing steps are fitted on training data rather than the complete dataset.

This helps prevent information from the test set from leaking into the training process.

### 3. Logistic Regression

Logistic Regression is used to estimate the probability of survival.

The model produces probabilities that can be converted into predicted class labels using a classification threshold.

### 4. Model Evaluation

The project explores multiple evaluation metrics:

- **Accuracy:** Overall proportion of correct predictions.
- **Precision:** How many predicted survivors actually survived.
- **Recall:** How many actual survivors the model identified.
- **F1-score:** Balance between precision and recall.
- **ROC-AUC:** Ability to rank positive examples above negative examples.
- **Log Loss:** Quality of predicted probabilities, with penalties for confident incorrect predictions.

### 5. Regularization Experiment

I experimented with different values of `C` in Logistic Regression.

In Scikit-learn, a smaller `C` applies stronger regularization, while a larger `C` applies weaker regularization.

The experiment compares training log loss, testing log loss and test accuracy to understand how regularization affects model performance.

### 6. Underfitting, Overfitting and Generalization

The final stage explores how model complexity affects learning.

- **Underfitting:** The model fails to capture important patterns.
- **Overfitting:** The model learns training-specific patterns that do not generalize well.
- **Generalization:** The model performs well on previously unseen data.

A validation split from the training data can help compare model configurations while keeping the final test set reserved for evaluation.

## Dataset

The notebook loads the Titanic dataset from OpenML using Scikit-learn.

The dataset used in the notebook contains 1,309 rows and 14 columns before project-specific feature selection and preprocessing.

The target variable is `survived`, where:

- `0` = Did not survive
- `1` = Survived

**Important:** Columns that reveal the outcome or information unavailable at prediction time must be excluded to avoid target leakage.

## How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
cd YOUR-REPOSITORY
```

Replace the placeholder URL with your actual GitHub repository URL.

### 2. Install the dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 4. Run the notebook

Open the project notebook and execute the cells from top to bottom.

An internet connection may be required to download the dataset from OpenML the first time.

Alternatively, upload the notebook to Google Colab and run it there.

## Repository Structure

```text
titanic-survival-prediction/
│
├── README.md
├── notebooks/
│   └── titanic_ml_journey_day_1_to_12.ipynb
├── data/
│   └── README.md
└── requirements.txt
```

This is a suggested structure. Adjust the filenames and folders to match the files actually present in your repository.

## Key Takeaways

Through this project, I am developing practical skills in:

- Understanding and cleaning real-world datasets.
- Performing exploratory data analysis.
- Engineering features for machine learning.
- Building reproducible preprocessing pipelines.
- Preventing data leakage.
- Training and evaluating classification models.
- Interpreting predicted probabilities and model parameters.
- Understanding regularization and model generalization.

## Future Improvements

- Compare Logistic Regression with Decision Trees and Random Forests.
- Use cross-validation for more reliable model comparisons.
- Tune hyperparameters using a validation strategy.
- Improve feature selection and feature engineering.
- Track experiments and document performance.
- Build a simple interface for making predictions on new passenger records.

## About This Project

This repository is part of my ongoing Machine Learning learning journey. I am documenting both the code and the reasoning behind each step to build a strong foundation in practical Machine Learning and Data Science.

**Learning by building. Improving through experiments. Understanding the why, not just the how.**

---

If you find this project useful, feel free to star the repository!

*Built with Python, Pandas and Scikit-learn.*
