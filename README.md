
# Assignment 11.1 – What Drives the Price of a Car?

## Overview

This project explores a dataset of ~426,000 used cars to determine **which features most influence a vehicle’s price**. The analysis is conducted for a used car dealership aiming to improve inventory decisions and pricing strategies based on consumer preferences.

We follow the **CRISP-DM** (Cross-Industry Standard Process for Data Mining) framework, applying it step by step — from data understanding to model deployment — to develop actionable insights from the data.

---

## Project Structure

```
project/
│
├─ data/
│   └─ vehicles.csv
├─ Assignment_11_1.ipynb      # Main Jupyter Notebook with full analysis
└─ Assignment_11_1_README.md    # Project documentation (this file)
```

---

## 🔁 CRISP-DM Workflow

### Business Understanding

**Objective:**  
Identify the key factors — such as age, mileage, brand, body type, and condition — that drive the resale price of used cars.

**Business Goal:**  
Help a used-car dealership:  
- Optimize inventory purchases.  
- Prioritize vehicles with the highest resale value.  
- Develop pricing strategies grounded in data.

---

### Data Understanding

**Source:** Kaggle used-car dataset (sampled from ~3 million rows).  
**Size:** ~426,000 vehicles.  
**Key Features:**  
- Numerical: `year`, `odometer`, `price`, `age`, `odometer_per_year`  
- Categorical: `manufacturer`, `model`, `condition`, `fuel`, `transmission`, `title_status`, `drive`, `size`, `type`, `paint_color`, `state`, `region`  

**Initial Exploration:**  
- Identified missing values and handled them using imputation.  
- Removed extreme outliers to improve model stability.  
- Explored distributions and relationships between features and price.

---

### Data Preparation

**Pre-processing Steps:**  
- **Imputation:** Median for numeric, most-frequent for categorical.  
- **Feature Engineering:**  
  - `age` = current_year − model_year  
  - `odometer_per_year` = odometer ÷ age  
  - Binary flags: `is_suv`, `is_truck`, `luxury_brand`, etc.  
- **Encoding:** One-hot encoding for categorical variables.  
- **Train-Test Split:** 80/20 split.

---

### Modeling

We modeled the log-transformed target (`log1p(price)`) using two regression models:

| Model | Description | Use Case |
|-------|------------|-----------|
| **Linear Regression** | Simple baseline for interpretability | Understand feature relationships |
| **Ridge Regression** | Adds regularization to handle multicollinearity | Improved generalization |

**Evaluation Metric:**  
- **RMSE (Root Mean Squared Error)** – chosen for its interpretability in the same units as price.

---

### Evaluation

 **Model Performance**  
- Compared RMSE on training and test sets to detect overfitting.  
- Interpreted regression coefficients to identify influential features.

 **Prediction Diagnostics**  
- **Parity Plot:** Checks alignment between actual and predicted prices.  
- **Residual Analysis:** Examines error distribution and bias.  
- **Calibration Plot:** Compares predicted and actual prices by decile.  
- **Error by Features:** Examines how residuals vary with odometer and body type.  
- **Top Absolute Errors:** Highlights the most mispredicted vehicles.

---

### Extended Visual Analysis

To deeply understand the data, we added **12+ visualizations** covering multiple perspectives:

| Type | Visualization | Purpose |
|------|--------------|----------|
| Correlation | Heatmap of numeric variables | Understand relationships |
| Distribution | KDE of `log1p(price)` | Price skewness & transformation |
| Trend | Price vs. Odometer / Year | Key drivers of value |
| Category Comparison | Boxplots by Condition, Transmission, Type | Price variation across categories |
| Brand Insights | Mean price by Manufacturer | Brand influence |
| Composition | Fuel Type Distribution | Market breakdown |
| Trendline | Median price by Year | Historical price evolution |
| Density | Hexbin of Odometer vs. Price | Non-linear relationships |
| Distribution | Violin by Drive Type | Spread and outliers |
| Performance | Residual Q-Q Plot, Error by Mileage | Model quality |

---

### Deployment & Insights

**Key Findings:**

- **Vehicle age and mileage** are the strongest price predictors — newer cars with fewer miles are valued higher.  
- **Condition and title status** significantly impact resale price.  
- **Brand value** drives price premiums — luxury brands retain value longer.  
- **SUVs and trucks** command higher prices than sedans.  
- **Fuel type and transmission** preferences reflect pricing variations.

**Actionable Recommendations:**

1. Prioritize acquiring newer, low-mileage cars.  
2. Focus on vehicles with clean titles and excellent condition.  
3. Highlight luxury brands and body types like SUVs in marketing.  
4. Use the model as a pricing decision support tool for trade-ins and inventory.  

---

## Next Steps

- Explore non-linear models (e.g., Random Forest, Gradient Boosting) for potentially improved accuracy.  
- Incorporate external economic or regional demand data.  
- Deploy a simple web or API interface for real-time price prediction.

---

## Tech Stack

- **Language:** Python 3.x  
- **Libraries:** pandas, numpy, seaborn, matplotlib, scikit-learn, scipy  
- **Environment:** Jupyter Notebook

---

## Key Takeaways

- Car price is influenced by a combination of **age, mileage, brand, body type, and condition**.  
- Even simple linear models, when paired with strong feature engineering and visualization, yield meaningful business insights.  
- Prediction diagnostics provide transparency and confidence in model reliability.


