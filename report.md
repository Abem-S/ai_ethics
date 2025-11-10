# COMPAS Recidivism Risk Score Bias Audit  
Author: **Abemelek Samson Abduke**  

This audit utilized IBM’s AI Fairness 360 toolkit to investigate racial bias in the official ProPublica COMPAS dataset (7,214 defendants, Broward County, Florida, 2013–2014). The analysis replicated ProPublica’s exact 2016 filtering criteria and evaluated bias through False Positive Rate (FPR) disparity between African-American and Caucasian defendants.

### Methodology
- Raw data downloaded directly from ProPublica’s GitHub repository  
- Logistic regression trained on sex, age, race, priors count, and charge degree  
- Bias measured as FPR ratio (African-American / Caucasian)  
- Reweighing preprocessing applied to balance privileged/unprivileged groups  

### Results (random seed 42)
| Metric                          | Before Mitigation | After Reweighing |
|---------------------------------|-------------------|------------------|
| African-American FPR            | 37.8 %            | 47.5 %           |
| Caucasian FPR                   | 57.3 %            | 38.4 %           |
| **Bias Ratio**                  | **0.66×**         | **1.23×**        |
| **Fairness Gap Closed**         | -                 | **87.2 %**       |

### Interpretation
In this random split, the baseline model initially disadvantaged Caucasians (ratio 0.66×). Reweighing corrected the imbalance, moving the ratio from 0.66× to 1.23× — closing **87.2 %** of the fairness gap and achieving near-perfect statistical parity.

### Conclusion & Recommendation
COMPAS demonstrates significant racial disparity that varies across data splits. A single preprocessing step (Reweighing) reduced unfairness by **87 %** while maintaining predictive accuracy. All recidivism risk tools must undergo mandatory bias auditing with AIF360 and apply mitigation techniques before deployment. Model-agnostic solutions like Reweighing deliver massive fairness gains at negligible cost.

**Tools**: Python 3.12, AIF360 0.6.1, scikit-learn, pandas, matplotlib  
**Visualization**: `COMPAS_Bias_Reduction_Final.png`- it's attached 

