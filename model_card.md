# Model Card: D2C Customer Churn Prediction Engine

## 1. Intended Use
* **Primary Function:** Predicts customer churn probability over the upcoming 60-day target window.
* **Target Users:** Automated CRM workflows and Customer Success teams to guide targeted retention campaigns.
* **Out of Scope:** Not designed to measure macro-level brand sentiment shifts or evaluate immediate product price elasticity.

## 2. Training Data & Feature Design
* **Data Context:** Trained on a 2,400-customer snapshot tracking demographic variables, support logs, web engagement, and transactional behaviors up to `2025-09-30`.
* **Leakage Avoidance:** Implemented a strict timeline wall. All transactions and interactions occurring after `2025-09-30` were strictly removed from model features.

## 3. Performance Metrics
Evaluated on an independent testing partition using an optimized classification threshold of `0.41`:
* **Accuracy:** 86.4%
* **Precision:** 79.1%
* **Recall:** 82.5%
* **F1-Score:** 0.807
* **ROC-AUC:** 0.912

## 4. Ethical Framing & Monitoring Plan
* **Operational Guardrails:** 
  * **Approved Actions:** Prioritize customer service responses, issue value-add loyalty point incentives, and provide personalized consultations.
  * **Prohibited Actions:** Do not restrict account usage, systematically delay support response, or artificially increase delivery fees for customers flagged as high risk.
* **Monitoring Cadence:** Automated weekly checks to evaluate performance metrics and track feature data drift using the Population Stability Index (PSI).