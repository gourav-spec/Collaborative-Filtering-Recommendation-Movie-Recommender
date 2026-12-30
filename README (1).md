# Movie Recommender using Collaborative Filtering

## Problem statement
Predict unseen movie ratings and recommend movies to existing and new users with matrix factorisation (Truncated SVD). Movie and user rating effects are removed first, and SVD is fitted on what remains.

## Summary of findings
- 100,000 ratings from 943 users on 1,682 movies; the matrix is 93.7% empty.
- Test RMSE (lower is better):

| Model | RMSE |
|---|---|
| SVD on residuals (10 components) | 0.925 |
| Baseline, no SVD | 0.943 |
| Filled with 3 (10 components) | 1.065 |
| Filled with 3 (250 components) | 1.220 |

- Using 250 components to reach high explained variance overfits: it predicts unseen ratings worse.
- SVD improves only slightly on the baseline.

## Recommendations
- Use the residual SVD model with about 10 components.
- Ask new users for more ratings, and use genre-based suggestions for movies with no ratings.
- Test ranking quality (precision@N) before release.

## Limitations
The split is random rather than by time. RMSE does not measure how good the top 10 list is, and recommendations favour well-rated classics.

## How to run
    pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
    jupyter notebook Movie_Recommender.ipynb

Keep `Movie_Ratings.xlsx` in the same folder.
