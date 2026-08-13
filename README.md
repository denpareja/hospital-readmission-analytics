# Hospital Readmission Risk Analytics

## Predicting 30-Day Hospital Readmissions and Evaluating Targeted Interventions

This project develops an end-to-end healthcare analytics workflow to identify patients at elevated risk of 30-day hospital readmission and evaluate how predictive modeling could support targeted interventions.

The project goes beyond model performance alone. It connects predictive analytics with operational and economic decision-making by estimating how many patients would need to receive an intervention, how many readmissions could potentially be captured, and how intervention effectiveness and cost affect expected financial outcomes.

---

## Project Objectives

The project addresses four main questions:

1. Can 30-day hospital readmissions be predicted using patient and encounter-level information?
2. Which machine learning model provides the strongest performance for identifying patients at risk?
3. How can the model's decision threshold be adjusted to support a realistic intervention strategy?
4. Under different intervention effectiveness and cost assumptions, what operational and financial impact could a targeted readmission program have?

---

## Project Workflow

The analysis was organized into six stages:

1. **Data Understanding**
   - Examined the dataset structure and variables.
   - Assessed data quality and the readmission outcome.

2. **Data Cleaning**
   - Addressed missing values and inconsistencies.
   - Prepared the dataset for downstream analysis.

3. **Exploratory Data Analysis**
   - Investigated patterns associated with 30-day readmission.
   - Examined the distribution of relevant patient and encounter characteristics.

4. **Feature Engineering**
   - Prepared predictor variables for modeling.
   - Created the final analytical dataset.

5. **Predictive Modeling**
   - Built and compared multiple classification models.
   - Evaluated performance using ROC-AUC and Precision-Recall metrics.
   - Selected a model and decision threshold based on the intervention objective.

6. **Intervention Analysis**
   - Estimated the operational impact of targeting high-risk patients.
   - Modeled potential readmissions prevented under different intervention effectiveness assumptions.
   - Performed sensitivity analysis across intervention costs and effectiveness levels.

---

## Predictive Models

Three classification approaches were evaluated:

- Logistic Regression
- Random Forest
- Gradient Boosting

Because 30-day readmission is an imbalanced outcome, model evaluation considered both ROC-AUC and Precision-Recall performance rather than relying on accuracy alone.

### Selected Model

**Gradient Boosting** was selected for the intervention analysis.

A probability threshold of **0.15** was used to identify patients considered sufficiently high-risk to receive an intervention.

---

## Operational Results

Using the selected Gradient Boosting model and a threshold of 0.15:

| Metric | Result |
|---|---:|
| Test population | 20,023 |
| Actual 30-day readmissions | 2,271 |
| Patients flagged for intervention | 4,008 |
| Population flagged | 20.0% |
| Readmissions captured | 882 |
| Percentage of readmissions captured | 38.8% |
| Precision | 22.0% |
| Patients flagged per readmission identified | 4.5 |

These results illustrate an important operational trade-off.

Rather than intervening on the entire patient population, the model identifies approximately **20% of patients** while capturing approximately **38.8% of observed 30-day readmissions** in the test population.

This provides a potential framework for concentrating limited care-management resources on a smaller group of higher-risk patients.

---

## Intervention Scenarios

The analysis modeled the potential impact of an intervention under different effectiveness assumptions.

| Intervention Effectiveness | Estimated Readmissions Prevented | Reduction in Total Readmissions |
|---:|---:|---:|
| 10% | 88 | 3.9% |
| 20% | 176 | 7.8% |
| 30% | 265 | 11.7% |
| 40% | 353 | 15.5% |
| 50% | 441 | 19.4% |

These estimates are scenario-based and should not be interpreted as observed causal effects.

---

## Example Economic Scenario

One illustrative scenario assumed:

- **$200** intervention cost per flagged patient
- **30%** intervention effectiveness
- **$15,000** cost associated with a readmission

Under these assumptions:

| Metric | Estimated Value |
|---|---:|
| Patients receiving intervention | 4,008 |
| Program cost | $801,600 |
| Estimated readmissions prevented | 265 |
| Estimated avoided readmission cost | $3,969,000 |
| Estimated net savings | $3,167,400 |
| Estimated ROI | 395.1% |

These values represent modeled estimates rather than realized savings.

---

## Sensitivity Analysis

Because intervention effectiveness and implementation costs are uncertain, sensitivity analysis was performed across multiple assumptions.

Intervention costs evaluated:

- $100 per patient
- $200 per patient
- $300 per patient
- $500 per patient

Intervention effectiveness was evaluated from **10% to 50%**.

The analysis demonstrates how the financial viability of the intervention changes as implementation cost and effectiveness vary.

![Intervention Sensitivity Analysis](reports/figures/intervention_sensitivity.png)

---

## Model Evaluation

### ROC Curve Comparison

The ROC curves compare the ability of the three models to discriminate between patients who were and were not readmitted within 30 days.

![ROC Curve Comparison](reports/figures/model_roc_comparison.png)

### Precision-Recall Curve Comparison

Because readmissions represent a minority outcome, the Precision-Recall curve provides additional insight into model performance when identifying higher-risk patients.

![Precision-Recall Curve Comparison](reports/figures/model_pr_comparison.png)

---

## Key Takeaway

The project demonstrates how predictive modeling can be translated into an operational healthcare decision framework.

The selected model does not attempt to identify every future readmission. Instead, it provides a way to prioritize a manageable subset of patients for potential intervention.

At the selected threshold, approximately **20% of the test population is flagged while 38.8% of observed readmissions are captured**.

The intervention analysis further demonstrates that the value of such a program depends not only on predictive performance, but also on:

- intervention effectiveness,
- intervention cost,
- healthcare resource availability,
- and the economic consequences associated with readmission.

---

## Limitations

Several limitations should be considered when interpreting the results.

First, the analysis is observational and retrospective. Model predictions identify statistical risk and do not establish causal relationships.

Second, the intervention effectiveness and cost assumptions used in the economic analysis are hypothetical scenarios. Actual effectiveness, implementation costs, and avoided costs would need to be validated using real-world program data.

Third, model performance was evaluated using a held-out test set from the available dataset. External validation using data from other hospitals and patient populations would be necessary before considering clinical deployment.

Finally, predictive performance alone is insufficient for clinical implementation. Prospective validation, workflow integration, fairness assessment, clinical review, and ongoing model monitoring would be required.

---

## Repository Structure

```text
hospital-readmission-analytics/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_modeling.ipynb
│   └── 06_intervention_analysis.ipynb
│
├── reports/
│   ├── figures/
│   │   ├── intervention_sensitivity.png
│   │   ├── model_roc_comparison.png
│   │   └── model_pr_comparison.png
│   ├── data_quality_report.csv
│   └── model_comparison.csv
│
├── dashboard/
├── sql/
├── requirements.txt
└── README.md

---

## Tools and Technologies
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Jupyter Notebook
Visual Studio Code
Git / GitHub

---

## Clinical and Analytical Perspective

Hospital readmission prediction is not only a classification problem. In practice, healthcare organizations must decide how predictive risk scores translate into actions under limited staffing, budget, and care-management capacity.

This project therefore emphasizes the connection between:

Prediction → Patient Prioritization → Intervention → Operational Impact → Economic Impact

That framework allows predictive analytics to support healthcare decision-making rather than functioning only as a modeling exercise.

---

## Disclaimer

This project is intended for educational and analytical purposes. The model has not been clinically validated and should not be used to make real-world patient care decisions.