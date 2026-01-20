# Metal Part Lifespan Prediction

## Overview
This project applies machine learning techniques to predict the operational lifespan of manufactured metal parts based on production process parameters and defect-related measurements.

The objective is to estimate component lifespan without relying on slow, destructive, and expensive physical testing, enabling better quality control and process optimisation in manufacturing environments.

> Academic project based on a fictitious manufacturing scenario.

---

## Problem Context
A manufacturing company is testing a new metal alloy that performs well under ideal conditions but is highly sensitive to variations in processing parameters. Small deviations during production can introduce defects that significantly reduce component lifespan.

Because direct lifespan testing is costly and destructive, the goal is to build a predictive model that:
- Estimates lifespan from readily measurable parameters
- Identifies which process factors most strongly influence durability
- Supports decisions on whether parts should be accepted or scrapped

---

## Data and Features
The dataset represents a **synthetic manufacturing scenario** and includes:
- Alloy composition percentages (e.g. nickel, iron)
- Production parameters (e.g. cooling rate, forge time)
- Defect indicators (e.g. small defect counts)
- Measured component lifespan (continuous target)

Exploratory analysis showed that:
- Nickel percentage is positively correlated with lifespan
- Iron percentage is negatively correlated with lifespan
- Cooling rate exhibits a **non-linear, bell-shaped relationship** with lifespan
- Small defects are strongly associated with reduced lifespan

These findings guided feature selection and model choice.

---

## Approach

### Regression Modelling
Two regression approaches were evaluated:
- Multivariate Linear Regression (with Ridge and Lasso variants)
- Artificial Neural Network (ANN)

Key steps:
- Feature standardisation using `StandardScaler`
- Consistent 80/20 train–test split with fixed random seed
- Cross-validation for hyperparameter selection
- Evaluation using MAE, MSE, and R²

The ANN was chosen to capture non-linear relationships observed during data exploration, particularly between cooling rate and lifespan.

### Classification Modelling
For comparison, lifespan was also discretised into quality categories:
- Binary classification (defective vs acceptable)
- Multi-class classification (low / medium / high lifespan)

Models evaluated:
- Logistic Regression
- Random Forest (with SMOTE applied to address class imbalance)

Classification was used to assess decision-threshold behaviour but was not the preferred operational approach.

---

## Results Summary
- Linear regression models achieved limited explanatory power (R² ≈ 0.12).
- The tuned ANN significantly outperformed all other models:
  - **MAE ≈ 143**
  - **MSE ≈ 31,659**
  - **R² ≈ 0.75**
- Random Forest performed best among classification models but required additional preprocessing steps and did not provide continuous lifespan estimates.

Based on performance and operational considerations, the **tuned ANN** was identified as the most suitable model for deployment, as it:
- Captures non-linear relationships effectively
- Provides direct lifespan predictions
- Avoids additional classification and balancing steps

---

## Key Insights
- Manufacturing parameters interact in non-linear ways that simpler models fail to capture
- Optimising cooling rate is critical for reducing defect formation and extending lifespan
- Defect indicators are predictive but may be costly to measure in practice, motivating further feature evaluation

---

## Data
The dataset used in this project represents a **fictitious manufacturing scenario** created for educational purposes. It does not contain real proprietary or personal information.

The dataset is **not included** in this repository. The notebook is shared with **precomputed outputs** so that results and visualisations can be reviewed directly on GitHub.

---

## Limitations
- The dataset represents a simplified production environment
- Real-world data would introduce additional noise and process variability
- Some predictive features may be expensive to measure operationally

---

## Future Work
- Evaluating model robustness under process drift
- Exploring physics-informed or hybrid modelling approaches
- Testing alternative models such as gradient boosting or support vector regression
- Assessing model performance without defect-based features to reduce inspection costs

---

## Notes
This repository is intended to demonstrate applied machine learning in an engineering context, with emphasis on interpretability, robustness, and practical decision support rather than production deployment.
