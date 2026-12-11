# Police-Reported Cybercrime in Canada – Classification

**Course:** PROG8431 – Data Analysis, Mathematics, Modeling and Algorithms  
**Assignment:** Group Presentation 2 – Classification  
**Team:** Group 2

## 1. Project Overview

The purpose of this project is to apply the classification methods learned in class using the same dataset from our previous regression project.

We use police-reported cybercrime data from Statistics Canada to predict whether a Canadian metropolitan area will have a Low or High cybercrime rate.

We build and compare two classification models:

- Logistic Regression
- Gaussian Naïve Bayes

## 2. Project Objectives

- Explore, clean and prepare the dataset.
- Create a binary dependent variable.
- Split the dataset into training and testing sets.
- Build Logistic Regression and Gaussian Naïve Bayes classifiers.
- Evaluate both models using confusion matrices, accuracy, balanced accuracy and F1-score.
- Determine which classifier is more suitable for our dataset.

## 3. Dataset

The dataset is provided by Statistics Canada.

- **Table Number:** 35-10-0002-01
- **Period:** 2014–2025
- **Data:** Police-reported cybercrime incidents and rates per 100,000 population.
- **Data File:** `35100002.csv`
- **Metadata File:** `35100002_MetaData.csv`

[Statistics Canada Dataset](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=3510000201)

## 4. Independent and Dependent Variables

### Independent Variables

- Year
- Previous-year cybercrime incidents
- Previous-year cybercrime rate

### Dependent Variable

Cybercrime Level:

- **0 – Low:** Cybercrime rate below 126.45.
- **1 – High:** Cybercrime rate equal to or above 126.45.

The classification threshold is based on the median cybercrime rate of the training dataset.

All selected independent variables are numerical. Therefore, One-Hot Encoding is not required.

## 5. Training and Testing Split

We use a chronological split because our objective is to predict future cybercrime levels using historical data.

| Dataset | Years | Observations | Percentage |
|---|---|---:|---:|
| Training | 2015–2022 | 272 | 68.86% |
| Testing | 2023–2025 | 123 | 31.14% |
| Total | 2015–2025 | 395 | 100% |

## 6. Classification Models

### Logistic Regression

Logistic Regression is a Generalized Linear Model (GLM) used for binary classification. It creates a linear decision boundary to separate the Low and High cybercrime classes.

### Gaussian Naïve Bayes

Gaussian Naïve Bayes uses Bayes' theorem to calculate class probabilities. It assumes that predictors follow a normal distribution within each class and are conditionally independent.

Unlike Logistic Regression, it can create a nonlinear decision boundary.

## 7. Model Evaluation

Both classifiers are evaluated using:

- Confusion Matrix
- Accuracy
- Balanced Accuracy
- F1-score

### Model Results

| Model | Dataset | Accuracy | Balanced Accuracy | F1-score |
|---|---|---:|---:|---:|
| Logistic Regression | Training | 88.97% | 88.97% | 0.8872 |
| Logistic Regression | Testing | 91.87% | 68.75% | 0.9554 |
| Gaussian Naïve Bayes | Training | 86.40% | 86.40% | 0.8549 |
| Gaussian Naïve Bayes | Testing | 91.87% | 68.75% | 0.9554 |

## 8. Dataset Challenges

- Class imbalance in the testing dataset.
- Changes in cybercrime rates over time.
- Possible relationships between independent variables.
- Differences in police reporting across metropolitan areas.
- Repeated observations from the same metropolitan areas.

## 9. Conclusion

Both Logistic Regression and Gaussian Naïve Bayes achieved the same testing results.

We prefer Logistic Regression because it is easier to interpret, achieved better training results and does not require conditional independence between predictors.

However, both classifiers performed equally well on the testing dataset.

Gaussian Naïve Bayes may be preferred when fast training is important and its assumptions are satisfied.

This project shows that accuracy alone is not enough to select the best classifier. We should also consider balanced accuracy, F1-score, confusion matrices, decision boundaries and model assumptions.

## 10. Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 11. Project Structure

```text
PROG8431-Cybercrime-Classification/
│
├── data/
│   ├── 35100002.csv
│   └── 35100002_MetaData.csv
│
├── notebook/
│   └── Grouptwo_Presentation_2_Classification.ipynb
│
└── README.md
```

## 12. How to Run the Project

### Step 1: Clone the repository

```bash
git clone https://github.com/zozdemir2026/PROG8431-Cybercrime-Classification.git
```

### Step 2: Open the project folder

```bash
cd PROG8431-Cybercrime-Classification
```

### Step 3: Create a virtual environment

```bash
python -m venv .venv
```

### Step 4: Activate the virtual environment (Windows PowerShell)

```powershell
.\.venv\Scripts\Activate.ps1
```

### Step 5: Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook ipykernel
```

### Step 6: Open the notebook

```bash
cd notebook
jupyter notebook Grouptwo_Presentation_2_Classification.ipynb
```

### Step 7: Run all notebook cells

Select the correct Python kernel and run all cells to reproduce the analysis, visualizations and classification results.

## 13. Team Members

- Senay Teweldebrhan
- Juan Camilo Chirivi
- Zeynep Ozdemir

## 14. Acknowledgements

We thank our professor for providing guidance and teaching the classification methods used in this project.

We also acknowledge Statistics Canada for providing the dataset.

This project was developed for educational purposes as part of the PROG8431 course.