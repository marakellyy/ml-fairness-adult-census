## Evaluating Fairness on the Adults Census Dataset

Dataset link: https://archive.ics.uci.edu/dataset/2/adult 

This project investigates algorithmic fairness in income prediction using supervised machine learning models trained on the Adult Census dataset. A baseline classification model and a Support Vector Machine (SVM) are implemented to predict whether an individual earns more than $50,000 per year. Model performance is evaluated not only in terms of accuracy, but also through multiple group fairness metrics, including statistical parity difference, disparate impact, equal opportunity difference, and false negative rate gap. Protected attributes are defined for race and sex, with “White” and “Male” treated as privileged groups, respectively. By comparing outcomes across privileged and unprivileged groups, this analysis highlights how different modeling choices can produce disparities in predictions and demonstrates the importance of fairness-aware evaluation in real-world machine learning systems.

## Methods
- Models: Random Forest, Support Vector Machine
- Fairness metrics:
  - Statistical Parity Difference
  - Disparate Impact Ratio
  - Equal Opportunity Difference
  - False Negative Rate Gap

## Dataset
Adult Census Income Dataset
