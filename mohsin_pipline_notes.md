# Pipeline & Evaluation Notes — Mohsin Raza
- *BMI Feature Engineering:* Added clinical Body Mass Index (Weight / Height^2) prior to splitting to capture body-mass scaling across all 7 obesity categories.
- *Leakage-Free Preprocessing:* Applied a stratified 80/20 train-test split (1,688 train / 423 test) before fitting SimpleImputer, StandardScaler, and OneHotEncoder on training data only.
- *Validation & Comparison:* Evaluated all 5 classifiers using 5-fold stratified cross-validation, Test Accuracy, Macro F1, and Macro OvR ROC-AUC.
