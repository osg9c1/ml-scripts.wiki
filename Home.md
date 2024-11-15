Generated a sample csv of supplier data based on Spain LTR superset data. Asked ChatGPT to help provide more insights on the data. 

ChatGPT : The dataset contains 172 columns and 9,724 entries. Key columns relevant for identifying and analyzing maintenance delays appear to include:

ID_MAINT: Unique identifier for each maintenance record.
SUP_COMPANY_CODE: Supplier company code, which is associated with the vendor.
DT_MAINT_START and DT_MAINT_END: Start and end dates for the maintenance work.
ESTIMATED_WORK_END_DATE (if available): Expected completion date, which can help determine delay duration.
CD_MAINT_STATUS: Status of maintenance (e.g., INVOICED), possibly indicating whether the job is complete or still ongoing.
Various cost-related columns: Potentially insightful for cost vs. delay analysis.
1. How to visualize supplier performance
2. How to build delay prediction model.

To investigate the causes and predict delays, we can:

Classification Model: Since we’re predicting a delay occurrence, models like logistic regression, random forest, or XGBoost are suitable. We’ll start with a logistic regression as a baseline.

Experimented with Random Forest and XBoost models. XGBoost provided more accuracy.
The code here is using the sklearn python library. 

