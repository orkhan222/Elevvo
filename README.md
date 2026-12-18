# Applied ML & Deep Learning Portfolio

Eight end-to-end projects across regression, clustering, classification, recommender systems, forecasting and deep learning. Each project goes from data exploration to modelling and evaluation in Jupyter notebooks.

## Projects

| # | Project | Data | Approach | Result |
|---|---|---|---|---|
| 1 | Student score prediction | Students Performance (1,000 records) | EDA, linear regression | Regression baseline with MSE and R2 |
| 2 | Customer segmentation | Mall Customers | Feature scaling, K-Means clustering | Income and spending segments |
| 3 | Forest cover type classification | UCI Covertype (581k records) | Random Forest, XGBoost, GridSearchCV | Multi-class benchmark on 116k test rows |
| 4 | Loan approval prediction | Loan applications | Logistic Regression, Decision Tree, Random Forest | Up to 92% accuracy |
| 5 | Movie recommender | MovieLens (100k ratings) | Truncated SVD, cosine similarity | Item-based recommendations with Precision@K |
| 6 | Music genre classification | GTZAN audio features | Random Forest vs PyTorch neural network | Up to 93% accuracy |
| 7 | Walmart sales forecasting | Walmart weekly sales | Linear Regression, XGBoost | Weekly sales regression |
| 8 | Traffic sign recognition | GTSRB (43 classes) | Custom CNN and MobileNet transfer learning (Keras) | 99.5% validation accuracy |

## Structure

```text
Task1 ... Task8/   one folder per project (notebooks)
data/              datasets used by the notebooks
```

## Run

```bash
pip install pandas numpy scikit-learn xgboost matplotlib seaborn torch tensorflow jupyter
jupyter notebook
```

## Tech stack

Python, Pandas, NumPy, scikit-learn, XGBoost, PyTorch, TensorFlow/Keras, Matplotlib, Seaborn
