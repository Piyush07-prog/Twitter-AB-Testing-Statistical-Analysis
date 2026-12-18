# Twitter A/B Testing & Statistical Analysis

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Statistics](https://img.shields.io/badge/Statistics-Hypothesis%20Testing-blue)
![Data Science](https://img.shields.io/badge/Data%20Science-A%2FB%20Testing-green)

## 📌 Project Overview

An end-to-end data science and statistical analysis project
evaluating whether Twitter's impression-based advertising
billing model reduces advertiser overspending compared to
the traditional click-based billing model.

## 🎯 Business Objectives

- Evaluate the effectiveness of impression-based billing.
- Identify overspending patterns across advertiser segments.
- Analyze advertiser budget-setting behavior.
- Validate findings through statistical hypothesis testing.
- Translate analytical findings into business recommendations.

## 📊 Dataset Overview

| Attribute | Details |
|---|---|
| Total Campaigns | 15,474 |
| Control Group | 7,733 |
| Treatment Group | 7,741 |
| Experiment Duration | One Week |
| Control Model | Click-Based Billing |
| Treatment Model | Impression-Based Billing |

## 🛠️ Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- SciPy
- Statsmodels
- Matplotlib
- Seaborn

## 📈 Statistical Methodologies

- Exploratory Data Analysis (EDA)
- Two-Proportion Z-Test
- Mann-Whitney U Test
- Welch's T-Test
- Kruskal-Wallis Test
- Levene's Test
- Logistic Regression with Interaction Effects
- Confidence Interval Analysis
- Advertiser Segmentation Analysis

## 🔍 Key Findings

| Performance Metric | Control | Treatment |
|---|---:|---:|
| Overspending Rate (>1%) | 73.92% | 66.92% |
| Mean Signed Overspend | 25.32% | 17.61% |
| Median Overspend | 6.46% | 4.63% |
| Median Campaign Budget | $65.38 | $38.60 |
| Mean Budget Utilization | 125.32% | 117.61% |

### Business Impact

- 7 percentage-point reduction in overspending incidence.
- Approximately 9.47% relative reduction in overspending incidence.
- Statistically significant improvements for small and large advertisers.
- Medium-sized advertisers require further investigation.
- Significant differences in advertiser budget distributions.
- No statistically significant difference in campaign spend
  variance at the 5% significance level.

## 💡 Strategic Recommendations

1. Implement a phased rollout of impression-based billing.
2. Prioritize small and large advertisers.
3. Conduct targeted follow-up experiments for medium-sized advertisers.
4. Monitor median overspending and segment-specific KPIs.
5. Validate advertiser budget-setting behavior through surveys.
6. Collect additional click, impression, and engagement data.

## 📂 Project Deliverables

| Deliverable | File |
|---|---|
| Python Analysis | [Jupyter Notebook](Twitter_AB_Testing_Piyush.ipynb) |
| Detailed Statistical Report | [Word Document](Twitter_AB_Testing_Piyush.docx) |
| Executive Presentation | [PowerPoint Presentation](Twitter_AB_Test_Piyush.pptx) |

## ⚠️ Data Limitations

The supplied dataset does not contain click counts,
impression counts, industry classifications, or engagement
metrics. These limitations are explicitly acknowledged
rather than estimated or fabricated.

The original CSV dataset is not currently included in
this repository and is required to reproduce the analysis.

## 🏆 Skills Demonstrated

- Data Cleaning and Preprocessing
- Statistical Hypothesis Testing
- A/B Experimentation
- Product Analytics
- Business Analytics
- Data Visualization
- Statistical Modeling
- Data-Driven Decision Making
- Business Storytelling
- Stakeholder Communication

## 👤 Author

**Piyush Kumar**

Data Science | Business Analytics | Statistical Analysis |
Python | Product Experimentation

[GitHub Profile](https://github.com/Piyush07-prog)
