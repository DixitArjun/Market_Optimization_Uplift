# Marketing Optimization using Uplift Modeling

A Data Science project that uses **uplift modeling** to estimate how different marketing interventions affect customer revenue and recommend the most effective treatment for each customer.

## Problem Statement

Traditional machine learning models predict customer revenue, but they do not answer an important marketing question:

> **Which treatment should be given to each customer to maximize incremental revenue?**

This project addresses that problem by modeling customer revenue under different treatment conditions:

* Discount
* Tech Support
* No treatment

The goal is to estimate the treatment effect for each customer and use it to optimize marketing decisions.

---

## Dataset

The project uses the `multi_attribution_sample.csv` dataset from Microsoft's SynapseML causal inference example.

The dataset contains customer/company characteristics, marketing treatment indicators, and revenue.

### Features

* Global Flag
* Major Flag
* SMC Flag
* Commercial Flag
* IT Spend
* Employee Count
* PC Count
* Size
* Tech Support
* Discount
* Revenue

The dataset is **not included in this repository**. Please obtain it from the original source.

---

## Methodology

### 1. Data Preparation

The data was prepared for treatment-effect modeling by separating the treatment groups and selecting customer characteristics as model inputs.

### 2. Treatment-Specific Models

Four XGBoost regression models were trained:

| Model    | Treatment Condition | Target  |
| -------- | ------------------- | ------- |
| Model 1A | Discount = 1        | Revenue |
| Model 1B | Discount = 0        | Revenue |
| Model 2A | Tech Support = 0    | Revenue |
| Model 2B | Tech Support = 1    | Revenue |

All models predict **Revenue**.

---

## 3. Counterfactual Revenue Prediction

Each customer's characteristics are passed through all four models to estimate revenue under different treatment scenarios.

For each customer:

```text
Predicted Revenue with Discount
Predicted Revenue without Discount

Predicted Revenue with Tech Support
Predicted Revenue without Tech Support
```

This allows the model to estimate how the same customer may respond to different interventions.

---

## 4. Uplift Modeling

Individual treatment effects are calculated as:

```text
Discount Uplift
= Predicted Revenue with Discount
  - Predicted Revenue without Discount
```

```text
Tech Support Uplift
= Predicted Revenue with Tech Support
  - Predicted Revenue without Tech Support
```

The treatment with the higher predicted uplift is selected as the recommended treatment for that customer.

---

## 5. Treatment Optimization

Customers are assigned to the treatment with the highest predicted incremental revenue.

The resulting recommendations are:

* **Discount** — customers predicted to benefit more from Discount
* **Tech Support** — customers predicted to benefit more from Tech Support

This creates a customer-level marketing treatment strategy rather than applying the same intervention to every customer.

---

## 6. Baseline Revenue

A separate control model is trained using customers who received neither Discount nor Tech Support.

```text
Discount = 0
Tech Support = 0
```

This model estimates the expected revenue for a customer under a no-treatment scenario.

The baseline is then compared with the predicted revenue under the customer's recommended treatment.

---

## 7. Expected Incremental Revenue

For each customer:

```text
Expected Incremental Revenue
=
Predicted Revenue under Recommended Treatment
-
Predicted Baseline Revenue
```

The expected incremental revenue is then aggregated across customers to estimate the potential revenue impact of the optimized treatment strategy.

---

## Results

The model produces a customer-level treatment recommendation based on predicted incremental revenue.

Key outputs include:

* Recommended treatment for each customer
* Discount uplift
* Tech Support uplift
* Expected incremental revenue
* Baseline revenue
* Expected optimized revenue

The model-estimated incremental revenue from the optimized treatment allocation is approximately **₹16.94M**.

> This represents **predicted incremental revenue**, not guaranteed or realized revenue.

---

## Visualizations

### Treatment Allocation

Shows the number of customers recommended for each marketing intervention.

![Treatment Allocation](images/treatment_allocation.png)

### Uplift Distribution

Shows the distribution of predicted incremental revenue for Discount and Tech Support.

![Uplift Distribution](images/uplift_distribution.png)

### Baseline vs Optimized Revenue

Compares predicted revenue without optimized treatment allocation against predicted revenue after applying the recommended treatments.

![Baseline vs Optimized Revenue](images/baseline_vs_optimized.png)

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost
* Matplotlib

---

## How to Run

### 1. Clone the repository

```bash
git clone <repository-url>
cd marketing-optimization-uplift-modeling
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Obtain the dataset

Download `multi_attribution_sample.csv` from the original dataset source and place it in the location expected by the notebook.

### 4. Run the notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/marketing_optimization.ipynb
```

and run the cells sequentially.

---

