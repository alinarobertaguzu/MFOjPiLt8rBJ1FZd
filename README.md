# Customer Happiness Prediction

## Project Overview
This project aims to predict whether a customer is **happy (1)** or **unhappy (0)** based on responses to a short post-delivery survey. The goal is to identify the key drivers of customer happiness and assess whether the survey can be simplified without losing predictive power.

The dataset consists of survey responses to six questions (X1–X6), each rated on a 1–5 scale, along with a binary happiness label (Y).

---

## Data Description

### Target
- **Y**: Customer happiness (0 = unhappy, 1 = happy)

### Features
- **X1**: Order delivered on time
- **X2**: Order contents as expected
- **X3**: Could order everything wanted
- **X4**: Satisfied with price
- **X5**: Satisfied with courier
- **X6**: App makes ordering easy

The dataset contains **126 observations** with no missing values.

---

## Methodology 
### Exploratory Data Analysis (EDA)
- Examined distributions, class balance, and feature variability
- Identified ceiling effects for delivery timeliness and app usability
- Observed threshold-like behavior for order accuracy
- Compared feature behavior between happy and unhappy customers

### Baseline Model
- Trained a **logistic regression** model as an interpretable baseline
- Evaluated using a stratified hold-out split and cross-validation
- Found reasonable accuracy but limited ability to detect unhappy customers

### Tree-Based Model
- Trained a **Random Forest classifier** to capture non-linear relationships
- Applied minimal, defensible tuning to reduce overfitting
- Achieved improved generalization and exceeded the target accuracy threshold

---

## Results
- **Best model**: Tuned Random Forest
- **Hold-out accuracy**: **81%**
- Improved balance between detecting happy and unhappy customers compared to the linear baseline
- Confusion matrix analysis showed better handling of negative customer experiences

---

## Feature Importance & Business Insights
Random Forest feature importance highlights the main drivers of customer happiness:
- **Courier satisfaction (X5)**
- **Delivery timeliness (X1)**
- **Order accuracy (X2)**

Price satisfaction (X4) and app usability (X6) showed relatively low importance.
This suggests that future surveys could potentially be simplified by deprioritizing or removing weaker questions, focusing instead on operational execution and delivery experience.

---

## Conclusion

Customer happiness in this dataset is driven primarily by reliability and service quality, rather than price or app usability. A tree-based model better captures the non-linear patterns present in survey responses and provides actionable insights for both prediction and survey design.

