# 📊 Facebook Post Engagement Prediction

## Overview
This project builds machine learning models to predict the number of likes a Facebook post will receive. Using data from a cosmetics brand's Facebook page, I developed and compared multiple regression models to understand what drives post engagement and make accurate predictions.

## Business Problem
Social media managers need to know what makes a post successful before publishing. This analysis answers: **What factors predict post likes, and which modeling approach works best?**

## Dataset
The dataset (`dataset_Facebook.csv`) contains 500 posts from a cosmetics brand's Facebook page with the following features:

**Post Characteristics:**
- Type (Photo, Status, Link, Video)
- Category
- Post timing (Month, Weekday, Hour)
- Paid promotion status

**Engagement Metrics:**
- Likes (target variable)
- Comments
- Shares
- Reach and impressions
- Engaged users

Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Facebook+metrics)

## Methodology

### Regression Modeling
- Created dummy variables for categorical features
- Built OLS regression model using statsmodels
- Analyzed which features significantly impact likes

### Bootstrap Analysis
- Constructed 95% confidence intervals for key coefficients
- Used 1000 bootstrap samples for robust uncertainty estimates
- Validated the relationship between comments/shares and likes

### Feature Selection
- Applied LassoLarsIC with BIC criterion
- Identified the most important predictors
- Reduced model complexity while maintaining performance

### Model Comparison
- Compared three Lasso regression approaches:
  - **BIC-based selection** (automatic feature selection)
  - **Full Lasso** (all features with regularization)
  - **Cross-validated Lasso** (CV-optimized)
- Split data: 90% train, 10% test
- Evaluated using Mean Squared Error (MSE)

## Key Findings

**Best Model:** Full Lasso Model 
- Outperformed both BIC selection and cross-validated approaches
- Moderate regularization worked better than aggressive feature selection

**Important Predictors:**
- Comments and shares strongly predict likes
- Post type significantly affects engagement
- Timing (hour, day) influences performance
- Some categories consistently perform better

## Technologies Used
- **Python 3.x**
- **pandas** - Data manipulation
- **numpy** - Numerical computing
- **statsmodels** - Statistical modeling (OLS regression)
- **scikit-learn** - Machine learning (Lasso, LassoCV, LassoLarsIC)
- **matplotlib** - Visualization

## Results & Visualizations
- Actual vs Predicted scatter plots
- Residual analysis
- Model performance comparison
- Feature importance analysis

## Future Improvements
- Add text analysis of post content
- Include sentiment analysis
- Test ensemble methods (Random Forest, XGBoost)
- Build a simple prediction interface
- Analyze image features for photo posts

## Practical Applications
Social media managers can use this model to:
- Predict engagement before posting
- Optimize posting schedule
- Choose the best content type
- Allocate budget to high-performing posts

---

*This project demonstrates statistical modeling and machine learning applied to social media analytics.*
