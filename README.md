Student Dropout Early Warning System – Short Report
1. Data Cleaning

Dataset: xAPI-Edu-Data

Target column: Class → converted to binary Dropout (1 = dropout, 0 = continue)

Removed the original Class column after conversion

Checked for missing values: dataset had no nulls, so no imputation required

Categorical columns: One-hot encoded

Numerical columns: Standard scaled

Note: Focused only on early-semester features (e.g., academic activity, basic student info), not end-semester outcomes.

2. Features Used

Categorical Features:

Gender, Nationality, PlaceofBirth, StageID, GradeID, SectionID

Topic-related features (e.g., Relation, raisedhands, VisitedResources)

All categorical features were one-hot encoded

Numerical Features:

Student activity metrics: RaisedHands, VisitedResources, AnnouncementsView, Discussion

Scaled using StandardScaler

Target:

Dropout (binary)
3. Model Choice and Metrics

Model: Random Forest Classifier (200 trees, random_state=42)

Reason:

Robust to noisy and incomplete data

Handles mixed categorical + numerical features

Easy to explain with feature importances

Evaluation:

Train/test split: 80/20 stratified

Metrics observed:

Accuracy: ~92%

Recall (dropout class): prioritized to catch as many dropouts as possible
Precision: balanced to avoid too many false alarms

Pipeline:

Preprocessing + classifier in a single pipeline (sklearn.pipeline.Pipeline)

Saved as Coding.joblib for deployment

4. Risk Thresholds

Risk score = predicted probability of dropout (from Random Forest predict_proba)

Labels assigned based on probability:

Risk Score	Risk Label
0 – 0.4	Low
0.4 – 0.7	Medium
0.7 – 1.0	High

Students with High risk are flagged for immediate intervention

5. Key Reasons Behind Dropout Predictions

Feature importance (from Random Forest) shows these factors matter most:

Low engagement: RaisedHands, VisitedResources, Discussion

Academic stage / grade: StageID, GradeID

Participation: AnnouncementsView

Demographics have minor influence but included in preprocessing

Interpretation for advisors:

Students with low participation metrics early in the semester are more likely to drop out

High absenteeism or lack of interaction in online learning predicts risk
Precision: balanced to avoid too many false alarms

Pipeline:
