# E-Commerce Customer Churn EDA

A comprehensive exploratory data analysis of an e-commerce customer behavior dataset, focusing on churn prediction patterns and feature interactions.

## Project Overview

This project analyzes customer churn in an e-commerce context by performing:
- **Univariate analysis**: Distribution of key features (membership, engagement, spending)
- **Bivariate analysis**: Churn patterns across demographics, behavior, and value metrics
- **Two-feature interactions**: Heatmap segmentation revealing high-risk customer segments
- **Feature ranking**: Correlation-based feature importance for predictive modeling

## Dataset

**File**: `ecommerce_customer_churn_dataset.csv`

Contains customer behavioral and transactional data with the following key features:
- **Target**: `Churned` (binary: 0=retained, 1=churned)
- **Engagement**: Login_Frequency, Session_Duration_Avg, Pages_Per_Session, Social_Media_Engagement_Score
- **Behavioral**: Cart_Abandonment_Rate, Days_Since_Last_Purchase, Wishlist_Items
- **Transactional**: Total_Purchases, Average_Order_Value, Lifetime_Value
- **Demographics**: Age, Membership_Years

## Key Findings

1. **Recency & Abandonment Risk**: High abandonment rate (>70%) combined with long purchase inactivity (>30 days) creates a severe churn risk segment
2. **Spending-Value Interaction**: Low spenders with low lifetime value show consistently higher churn rates
3. **Engagement Gap**: Churned customers show significantly lower login frequency and session engagement vs. retained cohorts
4. **Membership Paradox**: Membership duration alone is weakly predictive; behavioral metrics dominate

## File Structure

```
CustomerBehavior/
├── README.md                          # This file
├── customer_data_eda.ipynb           # Main analysis notebook (42 cells)
├── ecommerce_customer_churn_dataset.csv  # Dataset
└── requirements.txt                   # Python dependencies
```

## Analysis Sections

1. **Data Cleaning** - Removal of negative purchase records
2. **Churn Distribution** - Class balance and target overview
3. **Membership Duration** - Temporal patterns in loyalty
4. **Engagement Metrics** - Behavioral consistency between cohorts
5. **Order Value Analysis** - Outlier-aware price segmentation
6. **Age Demographics** - Age distribution and churn correlation
7. **Spending & Engagement Segments** - Quadrant-based cohort analysis
8. **Correlation Heatmap** - Multivariate relationships
9. **Feature Interactions** - Two-feature pivot tables by churn rate
10. **Feature Ranking** - Absolute correlation importance scores

## How to Run

### Prerequisites
```bash
pip install -r requirements.txt
```

### Execute Notebook
```bash
jupyter notebook customer_data_eda.ipynb
```

Then run cells sequentially or execute all via `Kernel > Restart & Run All`.

## Key Libraries

- **pandas**: Data manipulation, groupby, pivot operations
- **numpy**: Numerical computations
- **matplotlib & seaborn**: Visualizations
- **scikit-learn**: (Optional) For future predictive models

## Next Steps / Improvements

- [ ] Statistical hypothesis testing (Mann-Whitney U, Chi-square)
- [ ] ROC curves by feature thresholds
- [ ] Customer segmentation clustering (K-means, RFM)
- [ ] Missing value imputation strategy
- [ ] Predictive model pipeline (logistic regression, XGBoost)
- [ ] Confidence intervals on segment churn rates

## Author

Ahmet Salih Temel

## License

See LICENSE file (if applicable)
