# Bank Marketing Campaign Dataset

## Overview

This dataset contains information related to direct marketing campaigns conducted by a banking institution. The marketing campaigns were primarily based on phone calls. In many cases, multiple contacts were made with the same client to determine whether they would subscribe to a bank term deposit.

The objective of this dataset is to predict whether a client will subscribe to a term deposit ("yes" or "no").

---

## Files Included

- train.csv – Training dataset containing input features and the target variable.
- test.csv – Test dataset containing input features only.
- sample_submission.csv – Example submission file showing the correct output format.

---

## Input Variables

1. last_contact_date – Date of the last contact with the client  
2. age – Age of the client (numeric)  
3. job – Type of job (categorical)  
4. marital – Marital status  
   - Categories: "married", "divorced", "single"  
   - Note: "divorced" includes divorced or widowed clients  
5. education – Education level  
   - Categories: "unknown", "secondary", "primary", "tertiary"  
6. default – Has credit in default? ("yes", "no")  
7. balance – Average yearly balance in euros (numeric)  
8. housing – Has a housing loan? ("yes", "no")  
9. loan – Has a personal loan? ("yes", "no")  
10. contact – Contact communication type  
    - Categories: "unknown", "telephone", "cellular"  
11. duration – Duration of the last contact in seconds (numeric)  
12. campaign – Number of contacts performed during this campaign for this client (numeric, includes last contact)  
13. pdays – Number of days since the client was last contacted in a previous campaign  
    - -1 indicates the client was not previously contacted  
14. previous – Number of contacts performed before this campaign for this client (numeric)  
15. poutcome – Outcome of the previous marketing campaign  
    - Categories: "unknown", "other", "failure", "success"  

---

## Output Variable (Target)

16. target – Has the client subscribed to a term deposit?  
   - Values: "yes", "no"

---

## Task

Build a classification model to predict whether a client will subscribe to a term deposit based on the provided features.
