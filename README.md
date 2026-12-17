# House Price ML Projects

Complete machine learning projects on real CSV data, built step by step:
data exploration, train/validation/test split, feature scaling, models
written from scratch and compared with scikit-learn.

## Projects

- **house-price-regression.ipynb** — Predicts the median house value of
  California districts (20,640 rows). Regularized linear regression with
  gradient descent written from scratch, lambda chosen on a validation
  set, compared with scikit-learn LinearRegression and Ridge (same
  results). Test RMSE about $70k, MAE about $51k. Regularization helps
  only slightly: with 12,384 training rows and 8 features there is little
  overfitting to fix.

## Tools

Python, NumPy, Pandas, Matplotlib, scikit-learn, Google Colab
