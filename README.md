# Robust Machine Learning for Hepatitis C–Related Liver Disease Classification Using Routine Blood Tests

**Evaluating missing data and sex-based performance**

**Author:** Rahma Essa Nour

📓 **View the full notebook with outputs on Kaggle:** [HCV Prediction – Robustness and Fairness](https://www.kaggle.com/code/rahmaessanour/hcv-prediction-robustness-and-fairness)

## Key Finding

Both models showed strong discrimination (ROC-AUC ≥ 0.98), but under simulated missing laboratory data, ROC-AUC remained high while sensitivity declined substantially. This indicates that ROC-AUC alone may overestimate model robustness under incomplete clinical data.

## Research Questions

1. **Prediction:** Can routine blood tests distinguish participants with HCV-related liver disease from blood donors?
2. **Robustness:** How does model performance change when laboratory measurements are unavailable?
3. **Fairness:** Does predictive performance differ between male and female participants?
4. **Explainability:** Which clinical predictors contribute most to model discrimination?

## Data

Publicly available HCV dataset (UCI Machine Learning Repository; also on Kaggle): 615 participants with age, sex, and ten routine laboratory measurements (ALB, ALP, ALT, AST, BIL, CHE, CHOL, CREA, GGT, PROT). After excluding seven suspected blood donors, 608 participants were analysed (533 blood donors; 75 with hepatitis, fibrosis, or cirrhosis).

## Methods

- Stratified 80/20 train-test split
- Median imputation and class weighting within scikit-learn pipelines (no data leakage)
- Logistic regression and random forest
- Five-fold stratified cross-validation and held-out test evaluation
- Targeted and random missingness simulations (10–50%, 30 repetitions)
- Sex-based subgroup analysis
- Permutation feature importance

## Main Results

| Model | Test ROC-AUC | Sensitivity | Specificity |
|---|---|---|---|
| Logistic regression | 0.981 | 0.80 | 0.99 |
| Random forest | 0.998 | 0.73 | 1.00 |

- When AST was unavailable, random forest retained ROC-AUC = 0.996 but detected no liver disease cases at the default threshold.
- At 50% random missingness, mean sensitivity fell to 0.48 (logistic regression) and 0.20 (random forest).
- AST was the most important predictor for both models.

## Limitations

Small dataset (15 disease cases in the test set), possible spectrum bias, simulated missingness, median imputation only, and no external validation.

## Tools

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn

## Project Statement

This exploratory project was developed as a research and learning portfolio following foundational training in Python, Pandas, and machine learning. The author selected the research topic and questions, developed and implemented the analysis, chose the analytical approaches, and interpreted the results. AI-based tools were used to support learning, the refinement of research questions, code development, code review, and the editing of written explanations. The findings are intended for educational and research purposes and should not be interpreted as evidence of clinical validity.

## References

1. Lichtinghagen R, Klawonn F, Hoffmann G. HCV data [Dataset]. UCI Machine Learning Repository; 2020. https://doi.org/10.24432/C5D612
2. Pedregosa F, et al. Scikit-learn: Machine learning in Python. JMLR. 2011;12:2825–2830.
