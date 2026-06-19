# Predictive Student Risk Analysis & Retention Report

## 1. Executive Summary
Today’s learning platforms need systems which can predict students likely to underperform, show low participation, or drop out of their programs *prior* to their occurrence, leading to failure. This report proposes a **Student Risk Prediction and Early Warning system driven by AI** based on classification models.

The analysis is done based on students' learning behaviors, interaction frequency, progress on courses, and performance on assessments to categorize students into one of the three risk levels: **Low Risk**, **Medium Risk**, and **High Risk**. To evaluate different algorithms for prediction and choose the best one, we compare three classifiers: **Random Forest**, **XGBoost/Gradient Boosting**, and **Support Vector Machine (SVM)**.

The selected final classifier: **Random Forest classifier**, gives us **75.24% Test Accuracy** and **0.8918 ROC-AUC** to predict students’ risk categories with high accuracy and implement appropriate interventions.

---

## 2. Dataset Overview
The dataset consists of **1,030 clean student records** (after removing duplicates and identifying outliers) with **10 predictors** and 1 target:

* **Predictive Features**:
  1. `Course_Level`: Categorical difficulty tier (Beginner, Intermediate, Advanced) - encoded ordinally (0, 1, 2).
  2. `Attendance_Percentage`: Rate of lecture/classroom attendance (0% to 100%).
  3. `Assessment_Score`: Average grade on course quizzes/tests (0 to 100).
  4. `Assignment_Completion_Rate`: Proportion of homework assignments completed (0.0 to 1.0).
  5. `Login_Frequency`: Platform logins per week (0 to 30).
  6. `Study_Hours`: Self-reported study hours per week (0 to 40).
  7. `Activity_Count`: Count of weekly platform page/asset interactions (0 to 500).
  8. `Communication_Score`: Metric of active forum posting and email communication (0 to 100).
  9. `Course_Progress_Percentage`: Percentage of course material viewed/completed (0% to 100%).
  10. `Support_Interactions`: Number of help-desk tickets or support calls raised (0 to 10).
* **Target Variable**:
  * `Risk_Category`: Evaluated as `Low Risk`, `Medium Risk`, or `High Risk`.
  * **Class Balance**: Built to be balanced (33.3% per risk tier) to ensure that the classifiers do not develop a bias toward any single risk category.

---

## 3. Risk Prediction Strategy
Our ML pipeline strictly follows an engineering process that is standardized:
1. **Data Cleaning**:
   - **Removal of Duplicates**: 14 duplicated entries were identified and removed.
   - **Imputation of Missing Values**: Missing observations in the `Attendance_Percentage` (21 rows) and `Study_Hours` (20 rows) variables were imputed through median values from the corresponding features (`Attendance = 76.5%`, `Study Hours = 10.0 hrs`) to minimize information loss.
2. **Detection of Outliers**:
   - An isolation forest was applied to the numerical features matrix with contamination of 2%, which resulted in the detection of **21 outliers** (such as negative percentage of attendance or study hours more than 150 hours per week). Such entries were removed to protect the model.
3. **Preprocessing of Features and Scaling**:
   - `Course_Level` ordinal mapping: `{'Beginner': 0, 'Intermediate': 1, 'Advanced': 2}`.
   - Numerical features were scaled with a `StandardScaler` using just the training data set to avoid data leakage.
4. **Model Training**:
   - The data was split into **training dataset (80%)** (824 observations) and **testing dataset (20%)** (206 observations) through stratified sampling technique.
   - Three multiclass classifiers were trained: **Random Forest Classifier**, **XGBoost Classifier/Gradient Boosting** and **Support Vector Machine with RBF kernel**.
   - Stratified 5-Fold Cross-Validation was run on the training data set to measure stability.

---

## 4. Model Comparison
The performance of these models was analyzed using the hold-out test set (206 records), based on the following metrics. For multi-class metrics, the macro-averaged score was calculated.

| Model | CV F1-Score (Macro) | Test Accuracy | Test Precision (Macro) | Test Recall (Macro) | Test F1-Score (Macro) | Test ROC-AUC (OVR) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Random Forest** | 0.7010 | **75.24%** | **74.98%** | **75.29%** | **0.7498** | 0.8918 |
| **XGBoost/Gradient Boosting** | 0.6801 | 72.82% | 72.51% | 72.89% | 0.7262 | 0.8902 |
| **Support Vector Machine** | **0.7168** | 0.7087 | 0.7074 | 0.7092 | 0.7081 | **0.8965** |

### Model Analysis
* The **Random Forest** algorithm performed the best among all with **Accuracy** of **75.24%** and a **Macro F1-Score** of **0.7498**. It has equal performance when it comes to the precision and recall of all three classes with a good classification ability for Medium Risk vs. High Risk.
* Following by just a little bit is **XGBoost/Gradient Boosting**, which provided **Accuracy** of **72.82%** and **ROC-AUC** of **0.8902**.
* On the other hand, the **Support Vector Machine (SVM)** model obtained the highest Macro F1-Score using 5-Fold CV method (**0.7168**) and the highest Area Under the ROC Curve for multiclassification problem (**0.8965**). Nevertheless, the test results were slightly worse than the **Random Forest** algorithm.
* **Decision**: **Random Forest** is chosen as the production model based on test Accuracy and recall rate of High Risk class (84%).

---

## 5. Feature Importance Analysis
Next, we have calculated the importance of features from the Random Forest and Gradient Boosting models.

| Feature | Random Forest Importance | Gradient Boosting Importance | Analysis & Role |
| :--- | :---: | :---: | :--- |
| **Assignment Completion Rate** | **22.96%** | **29.35%** | **Primary Risk Indicator**: Reflects homework diligence. Dropping below 60% completion is the single strongest warning of academic risk. |
| **Course Progress Percentage** | **17.33%** | **13.66%** | **Engagement Driver**: Indicates how far a student has advanced through the syllabus. Lagging progress is highly correlated with High Risk. |
| **Attendance Percentage** | **14.07%** | **11.50%** | **Retention Driver**: Fundamental class participation. Students with attendance below 70% represent the core high-risk cluster. |
| **Activity Count** | 9.83% | 8.73% | Reflects platform micro-interactions. Low clicks represent low online engagement. |
| **Communication Score** | 9.30% | 10.36% | Forum/post activity. Active communication is a strong buffer against risk. |
| **Assessment Score** | 7.68% | 8.07% | Direct reflection of academic comprehension. |
| **Study Hours** | 7.30% | 7.58% | Self-reported effort metric. |
| **Support Interactions** | 6.18% | 7.08% | Help tickets. Rising tickets can signal a struggling student. |
| **Login Frequency** | 4.16% | 3.15% | Basic access metric; has minor predictive value compared to actual activity. |
| **Course Level** | 1.20% | 0.51% | Minimal impact, suggesting risk behaviors are consistent across course levels. |

---

## 6. Key Findings: Business Questions Answered

### Q1: Which student attributes have the greatest impact on predicting student risk?
The **Assignment Completion Rate (22.96%)**, **Course Progress (17.33%)**, and **Attendance Percentage (14.07%)** have the highest effect. All three make up over **54.3%** of decision-making in the model.

### Q2: Can students at risk of low performance be identified before final assessments?
**Yes.** Since our features focus on behaviors happening throughout the semester (weekly login frequency, attendance, current progress, assignment completion rate), we can identify students' risk level prior to any final tests.

### Q3: Which machine learning model produces the most accurate risk predictions?
The **Random Forest Classifier** algorithm gives us the most accurate predictions, having **Accuracy = 75.24%**, **macro F1-score = 74.98%**, and **ROC-AUC score = 0.8918** on the test set.

### Q4: How do attendance, assessment scores, and activity levels influence risk classification?
* **Attendance:** This attribute serves as the gatekeeper. When the attendance is lower than 70%, the student is classified as High Risk.
* **Assessment Scores**: Acts as a grade predictor. Low assessment scores denote difficulty, moving students from Low to Medium or High Risk.
* **Activity Levels**: Acts as an engagement predictor. Higher activity levels (clicks, forum posts, logins) move a student towards the Low Risk designation.
* **Support Interactions**: Acts as a difficulty predictor. High levels of support tickets accompanied by little progress denote difficulty.

### Q5: Which students are classified as High Risk, Medium Risk, and Low Risk?
In our test dataset of 206 students, **137 students** are designated as being at risk (68 High Risk, 69 Medium Risk). The entire list of students at risk has been exported into **`high_medium_risk_students.csv`** file and will be our active outreach list. The five most risky are:

| Student ID | Predicted Risk Tier | Prob. of High Risk | Prob. of Medium Risk |
| :---: | :---: | :---: | :---: |
| **STU0326** | High Risk | 99.11% | 0.15% |
| **STU0027** | High Risk | 97.43% | 0.87% |
| **STU0568** | High Risk | 96.69% | 1.69% |
| **STU0834** | High Risk | 96.62% | 1.36% |
| **STU0239** | High Risk | 94.61% | 3.52% |

### Q6: What is the precision, recall, F1-score, and ROC-AUC score of each model?
* **Random Forest Classifier**: Precision = **74.98%**, Recall = **75.29%**, F1-Score = **0.7498**, ROC-AUC = **0.8918**
* **XGBoost/Gradient Boosting**: Precision = **72.51%**, Recall = **72.89%**, F1-Score = **0.7262**, ROC-AUC = **0.8902**
* **Support Vector Machine**: Precision = **70.74%**, Recall = **70.92%**, F1-Score = **0.7081**, ROC-AUC = **0.8965**

### Q7: How can predictive risk analysis help improve student outcomes?
As weekly activity logs are entered into `best_model.pkl`, the learning platform is able to automatically determine a risk category of the student. Such an early-warning mechanism will enable advisors to change the strategy from being reactive (where help is provided after the failure happens) to being proactive (where students are helped at the first sign of warning).

### Q8: What intervention strategies should be recommended based on model predictions?
Our recommendation is a **Tiered Intervention Playbook**, which is directly tied to the model's predictions (refer to Section 7).

---

## 7. Business & Intervention Recommendations

Based on the findings of our model, we make the following recommendations on strategic interventions:

### Tiered Academic Intervention Playbook

```mermaid
graph TD
    A[Weekly Activity logs scored by RF Model] --> B{Risk Tier?}
    B -->|Low Risk| C[Standard Learning Path - No action]
    B -->|Medium Risk| D[Tier 2 Intervention: Automated Nudges]
    B -->|High Risk| E[Tier 1 Intervention: Direct Human Outreach]
    
    D --> D1[Low-progress nudges via email]
    D --> D2[Targeted content recommendations]
    D --> D3[Peer-study group invitations]
    
    E --> E1[Urgent 1-on-1 advisor outreach]
    E --> E2[Mandatory attendance recovery]
    E --> E3[Academic improvement contract]
```

#### Tier 1: High Risk Interventions (Predicted High Risk, Prob > 70%)
* **Urgent Advisor Outreach:** Mandatory 1-on-1 video meeting should be arranged by the student success team within 48 hours to identify the source of the problem (technical, academic, or personal).
* **Academic Action Plan:** Arrangement of weekly milestone plan with restricted access to future modules until current tasks are completed.
* **Mandatory Tutoring:** Allocation of teaching assistants to help the student with particular modules where his/her assessment score is low.

#### Tier 2: Medium Risk Interventions (Predicted Medium Risk)
* **Automatic Behavioral Nudges:** Email reminders about missing assignments with suggestions how to recover.
* **Discussion Forum Nudges:** Automated nudge if the score of participation in discussion forums is low.
* **Study Group Nudges:** Automated invitation to join a group study of peers in the corresponding course level.

#### Tier 3: Low Risk Support (Predicted Low Risk)
* **Engagement**: Normal learning process.
* **Gamification and Badge Program**: Give badges for high engagement in order to maintain momentum.
