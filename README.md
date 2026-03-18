# Customer Churn Prediction

## Overview
This project predicts customer churn using machine learning models. The pipeline trains multiple models, evaluates performance, and outputs results for review.

## Dataset
- Place the CSV files inside a folder called `data/`:  
  - `train.csv` – training data  
  - `test.csv` – testing data  

## Models Used
- Decision Tree  
- Random Forest  
- Support Vector Machine (SVM)  
- Multi-Layer Perceptron (MLP)  
- Ensemble Stacking  

## Preprocessing
- Missing numeric values are filled with the mean  
- Categorical features are one-hot encoded  

## Usage
1. Open the notebook:  
```
customer_churn_prediction.ipynb
```
2. Ensure the `data/` folder contains the CSV files  
3. Run all cells in order  

## Output
- The notebook prints:  
  - Accuracy for each model  
  - Confusion Matrix  
  - Classification Report  
  - Ensemble prediction score  

## Project Structure
```
project_folder
│
├── data
│   ├── train.csv
│   └── test.csv
│
├── customer_churn_prediction.ipynb
└── README.md
```

## Requirements
- Python 3.x  
- Libraries: `pandas`, `numpy`, `scikit-learn`  

Install dependencies:
```
pip install pandas numpy scikit-learn
```
