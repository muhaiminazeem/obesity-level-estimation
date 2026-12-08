# Estimation of Obesity Levels — AI Group Project

## Overview

This project estimates obesity levels across 7 categories (`Insufficient\_Weight`, `Normal\_Weight`, `Overweight\_Level\_I`, `Overweight\_Level\_II`, `Obesity\_Type\_I`, `Obesity\_Type\_II`, `Obesity\_Type\_III`) using body measurements and lifestyle features from the UCI *Estimation of Obesity Levels Based on Eating Habits and Physical Condition* dataset. It engineers a `BMI` feature, performs a leakage-free stratified train/test split, trains and compares five supervised classifiers (Gaussian Naive Bayes, Decision Tree, Random Forest, Gradient Boosting, and MLP Neural Network), explores unsupervised structure with PCA and K-Means, and provides a profile prediction function.

## Group Members

* Muhaimin Azeem
* Naeem Akmal
* Mohsin Raza

## Dataset

* **Dataset:** UCI Machine Learning Repository — *Estimation of Obesity Levels Based on Eating Habits and Physical Condition* (`ObesityDataSet\_raw\_and\_data\_sinthetic.csv`, 2,111 rows, 16 input features + target `NObeyesdad`; also supports automatic fallback via OpenML if no local/Drive CSV is present).

## How to Run

1. Install dependencies:

```bash
   pip install -r requirements.txt
   ```

2. Run the notebook (`Obesity\_Level\_Estimation\_Complete.ipynb`) in Jupyter or Google Colab, or run the script:

```bash
   python Obesity\_Level\_Estimation\_Complete.py
   ```

## AI Assistance Disclosure

AI coding assistance was used to help structure, comment, and refine parts of the notebook. All group members have reviewed the code and pipeline and can explain how the preprocessing, models, evaluation, and predictions work.

