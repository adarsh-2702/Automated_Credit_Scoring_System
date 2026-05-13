# Automated Credit Card Approval System

## Project Overview
This project addresses a critical challenge in the banking sector: the manual and error-prone process of evaluating credit card applications. By leveraging machine learning, this system automates the prediction of applicant creditworthiness, enabling faster decision-making while minimizing financial risk for the institution.

## Business Problem
Banks receive thousands of applications daily. Manually reviewing these is time-consuming and inconsistent. A lack of standardized risk assessment can lead to:
1.  **Default Risk:** Approving applicants who are likely to fail payments.
2.  **Opportunity Cost:** Rejecting profitable, low-risk applicants.
3.  **Operational Inefficiency:** High overhead costs due to manual labor.

This project solves these issues by providing a data-driven classification model that categorizes applicants as 'High Risk' or 'Low Risk' instantly.

## The Dataset
The project utilizes two primary datasets:
* **Application Record:** Contains applicant demographics (income, education, age, employment length, etc.).
* **Credit Record:** Contains historical payment status tracking for the same applicants.

## Technical Approach
1.  **Data Integration:** Merged demographic and payment data using unique IDs.
2.  **Target Engineering:** Developed a labeling logic where 'High Risk' is defined by a history of payments overdue by 60 days or more.
3.  **Feature Engineering:** * Resolved data anomalies (e.g., negative values in days-based columns).
    * Transformed raw data into intuitive features like 'Age in Years' and 'Years of Employment'.
    * Applied categorical encoding and missing value imputation.
4.  **Machine Learning:** Implemented a **Random Forest Classifier** (Ensemble Method) to handle class imbalance and capture non-linear relationships between applicant traits and risk.
5.  **Deployment:** Developed a user-friendly interface using **Streamlit** for real-time risk assessment.

## Key Performance Metrics
* **Accuracy:** 84%
* **Recall (High-Risk Detection):** 54%
* **ROC-AUC Score:** High discriminatory power between good and bad applicants.

The model is intentionally tuned to be conservative, prioritizing the identification of high-risk candidates to protect the institution's capital.

## How to Run the Project
1.  **Model Training:** Open the provided notebook in Google Colab, upload the CSV files, and run all cells to generate `credit_model.pkl`.
2.  **Web Interface:** Ensure you have Streamlit installed (`pip install streamlit`).
3.  **Launch:** Run `streamlit run app.py` to open the prediction dashboard in your browser.

## Strategic Impact
This project represents more than just a technical exercise; it demonstrates the ability to transform raw, messy data into a strategic business asset. 

By automating a core financial process, this solution:
* **Bridging Theory and Practice:** Converts complex payment behaviors into actionable binary classifications that non-technical stakeholders can use.
* **Prioritizing Financial Integrity:** Focuses on Recall to ensure that the detection of "Bad Debt" is prioritized, directly protecting the organization's bottom line.
* **Scalable Decision Making:** Moves beyond static spreadsheets to a dynamic, deployable tool that can scale with an organization's growth.
* **End-to-End Ownership:** Displays the capability to handle the entire lifecycle of a data product—from raw data ingestion to a functional, user-facing deployment.
