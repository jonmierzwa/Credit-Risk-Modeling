# Credit Risk Modeling
- Objective: Model risk of loan applicants to determine if their requests should be approved or not. Leverage a Decision Tree classifier to determine if applicants are too risky. Become familiar with process of building a model and exporting it for use by external agents.
- Dataset: Loan aaplication data taken from Kaggle that consists of about 900 entries. 
- Approach: Load in raw dataset, conduct EDA, data cleaning/preprocessing, build classifer through Cross Fold validation process, and evaluate model performance. 
- Key Findings: The features with the most predictive power in our Decision Tree model proved to be the loan amount, duration, and age of applicant. The model yielded an overall accuracy rate of about 64% against the test set and had a slightly easier time predicting the risky applicants, as opposed to the non-risky ones.
