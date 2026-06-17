# Part 3: Churn Prediction Model & Model Card

## Project Overview
This repository delivers the end-to-end predictive machine learning classification architecture for the D2C Personal-Care Brand. It features a data-leakage-protected engineering workflow, an optimized Random Forest classifier, structured performance tracking, and a business-aligned model card.

## Deliverables Checklist
* `churn_model.ipynb`: Data preparation, baseline modeling, Random Forest training, and threshold tuning.
* `model.pkl`: Serialized binary pipeline dictionary including features list and imputation data.
* `metrics.json`: Structural evaluation results tracking accuracy, precision, recall, and confusion matrix parameters.
* `error_analysis.md`: Detailed business trade-off report auditing Type I and Type II errors across 10 specific profiles.
* `model_card.md`: Standardized model card outlining performance limitations and ethical guidelines[cite: 1].

## Local Execution Workflows
1. Verify `rfm_modeling_snapshot.csv` is present in your local workspace root directory[cite: 1].
2. Configure local environment packages:
```bash
   python -m pip install -r requirements.txt