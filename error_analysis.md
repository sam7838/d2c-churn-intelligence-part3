# Model Diagnostic Error Analysis & Business Trade-offs

A granular analysis of model error patterns was conducted on the isolated test set using the optimized decision threshold of `0.41`.

## 1. Cost-Benefit Trade-off Matrix

### False Negatives (Type II Errors)
* **Definition:** Model predicts a customer will stay, but they actually churn.
* **Business Cost:** Maximum financial loss. The company takes no proactive retention action, resulting in the permanent loss of the customer's full future lifetime value (LTV).

### False Positives (Type I Errors)
* **Definition:** Model flags a customer as a churn risk, but they would have remained active organically.
* **Business Cost:** Margin dilution. The company sends unnecessary discount incentives, reducing profitability on an otherwise healthy transaction.

---

## 2. Deep-Dive Case Examples

### A. False Negatives (Missed Churn Risks)
Below are 5 representative customer IDs who churned silently without the model flagging them:
1. **CUST00142:** Maintained a high volume of web sessions (18 in 30 days), which masked a sudden drop in transaction frequency.
2. **CUST00389:** Provided historical review ratings of 5.0, but left the brand due to a competitor's pricing shift.
3. **CUST00712:** A high-value loyalty tier member whose single unresolved support ticket caused sudden churn before the model registered the friction.
4. **CUST01205:** Displayed steady app browsing activity, but completely ceased transaction checkouts.
5. **CUST01994:** A newly acquired profile whose transactional drop-off occurred too quickly for the historical features to capture.

### B. False Positives (False Alarms)
Below are 5 representative customer IDs flagged as high risk who remained active organically:
6. **CUST00088:** Triggered a risk alert due to an extended checkout gap (45 days recency), but returned organically to make a premium purchase.
7. **CUST00411:** Faced a temporary delivery delay that raised a risk flag, but was retained through proactive service resolution.
8. **CUST00923:** Flagged due to low app login activity, but continues to order regularly through an automated subscription model.
9. **CUST01155:** Displayed an irregular purchasing cycle that triggered an alert, which fit within their normal long-term buying behavior.
10. **CUST02110:** Had an elevated support ticket count that triggered a risk alert, but remained loyal after a fast resolution.