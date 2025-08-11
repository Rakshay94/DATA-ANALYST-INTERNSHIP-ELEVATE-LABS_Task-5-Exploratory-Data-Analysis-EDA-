# Titanic EDA — Report

**Objective:** Exploratory Data Analysis (EDA) on the Titanic train dataset to extract insights on survival patterns, relationships, and anomalies.

## Data overview

- Rows, columns: (891, 12)

- Columns: PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked

### Missing values (before imputation)

- PassengerId: 0

- Survived: 0

- Pclass: 0

- Name: 0

- Sex: 0

- Age: 177

- SibSp: 0

- Parch: 0

- Ticket: 0

- Fare: 0

- Cabin: 687

- Embarked: 2


## Univariate analysis

### Age

![Age distribution](../screenshots/age_distribution.png)

Observation: Age distribution shows a concentration between 20-40 years with some children and elderly passengers. Median imputation used for missing values.

### Fare

![Fare distribution](../screenshots/fare_distribution.png)

Observation: Fare distribution is right-skewed; log-transform reduces skew.

### Categorical counts

![Categorical counts](../screenshots/categorical_counts.png)

Observation: Most passengers embarked from 'S' and majority are in 3rd class. Sex skew: more males than females.

## Bivariate analysis

### Survival by Sex

![Survival by Sex](../screenshots/survival_by_sex.png)

Observation: Females have much higher survival rate (~0.74) than males (~0.19).

### Survival by Pclass

![Survival by Pclass](../screenshots/survival_by_pclass.png)

Observation: First class passengers have notably higher survival rates than third class.

### Survival by Embarked

![Survival by Embarked](../screenshots/survival_by_embarked.png)

Observation: Passengers from some embarkation points show different survival rates; 'C' and 'Q' vary from 'S'.

### Age by Survival

![Age by Survival](../screenshots/age_by_survival.png)

Observation: Younger passengers appear to have a slightly higher likelihood of survival; distribution overlaps.

## Feature engineering

Added features: `Title` (extracted from Name), `FamilySize`, `IsAlone`, `FamilyBucket`.

![Survival by Title](../screenshots/survival_by_title.png)

![Survival by Family Size](../screenshots/survival_by_family.png)

Observation: Titles like 'Mrs' and 'Miss' show higher survival; being alone tends to reduce survival probability.

## Missing value handling

Missing before imputation:

- PassengerId: 0

- Survived: 0

- Pclass: 0

- Name: 0

- Sex: 0

- Age: 177

- SibSp: 0

- Parch: 0

- Ticket: 0

- Fare: 0

- Cabin: 687

- Embarked: 2

Missing after simple imputation (Age->median, Embarked->mode, Fare->median):

- PassengerId: 0

- Survived: 0

- Pclass: 0

- Name: 0

- Sex: 0

- Age: 0

- SibSp: 0

- Parch: 0

- Ticket: 0

- Fare: 0

- Cabin: 687

- Embarked: 0

## Multicollinearity (VIF)

VIF values for selected numeric features saved to `vif_values.csv`. High VIFs (>5 or 10) indicate multicollinearity concerns.

| feature   |     VIF |
|:----------|--------:|
| Pclass    | 3.63797 |
| Age       | 3.8778  |
| SibSp     | 1.55946 |
| Parch     | 1.54551 |
| Fare      | 1.66671 |

## Summary of findings

- **Sex**: Female passengers had substantially higher survival rates.

- **Pclass**: Higher socio-economic class (1st) survived more.

- **Age**: Children and younger passengers had relatively better survival.

- **Fare**: Correlates with class; outliers exist and skewness handled by log transform.

- **Family**: Small families/alone passengers had lower survival; feature engineering useful for modeling.

## Interview Questions (short answers)

1. **What is EDA?** EDA is the process of summarizing main characteristics of a dataset, often using visual methods, to guide further analysis.

2. **Which plots for correlation?** Heatmap, scatter plots, pairplots.

3. **Handle skewed data?** Log transform, Box-Cox, or winsorization.

4. **Detect multicollinearity?** Correlation matrix and Variance Inflation Factor (VIF).

5. **Univariate/Bivariate/Multivariate?** Analyses involving one, two, or more variables respectively.

6. **Heatmap vs Pairplot?** Heatmap shows correlations between variables; pairplot shows pairwise scatterplots and distributions.

7. **Summarize insights?** Use bullet points, link patterns to business context, and recommend next steps like feature engineering and modeling.


---
Generated automatically by the EDA script.
