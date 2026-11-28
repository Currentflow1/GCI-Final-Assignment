# Telecom Churn: Retention Proposal (GCI World 2026 Final Assignment)

Find which customers of Company A to contact with a retention offer, and which offer to send, so the campaign pays for itself.

**Result:** contacting the 24,715 customers (25%) whose expected gain beats the cost of an offer nets about **+$543K per year**, against about -$88K for contacting the same number at random. The dollar figures rest on assumed values: 15% save rate, 50% margin, $30 per contact. A pilot with a control group is proposed to measure the real save rate.

## Files
| File | What it is |
|---|---|
| `Churn_Retention_Proposal.pdf` | The report (8+ slides) |
| `main.ipynb` | Notebook with all outputs and charts |
| `target_list_simple.csv` | Ranked list of the 24,715 customers to contact, with the recommended offer |
| `figures/` | Charts used in the slides |

## How to run
1. Put `Client.csv` and `Record.csv` (course data, not included here) in the same folder as the notebook.
2. `pip install scikit-learn pandas numpy matplotlib jupyter`
3. Open `churn_analysis_executed.ipynb` and run all cells.

## Method in one paragraph
Logistic regression on nine usage, billing and handset fields plus two flags (tenure of 10–12 months, handset over 330 days). Demographic fields are not used. Customers are scored out-of-fold (ROC-AUC 0.612, 5-fold CV). A customer is contacted when churn risk × save rate × margin × 12 × monthly revenue exceeds the cost per contact. Offers are chosen by simple rules.

## Limits
The 50% churn rate is far above the usual 5–10% and is probably a sampling artifact. The data has no contract field, so the one-year churn jump is an inference. The save rate is assumed, not measured.
