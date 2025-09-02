Amazon Product Recommendation System
Overview

Build a recommendation system using Amazon product reviews to suggest products to customers based on their past ratings. The project extracts insights from the data and evaluates multiple recommendation approaches.

Objective

Predict products a customer is likely to interact with.

Compare models to find the most effective recommendation method.

Provide actionable insights for improving recommendations.

Methodology

Rank-Based System: Recommends top-rated and popular items. Simple baseline, non-personalized.

Collaborative Filtering (Similarity-Based):

User-User: Personalized recommendations based on similar users.

Item-Item: Recommends items similar to what the user liked; more scalable.

Model-Based Collaborative Filtering (SVD):

Matrix factorization to uncover latent features.

Best RMSE and handles sparse interactions well.

Key Findings

Dataset skewed toward high ratings (4–5 stars).

Optimized SVD achieved lowest RMSE → best prediction accuracy.

Item-Item Similarity competitive for precision, recall, and explainable recommendations.

Rank-Based useful as fallback for new users/items (cold start).

Recommendations

Use Optimized SVD for overall accuracy.

Use Item-Item Similarity for explainable, diverse recommendations.

Use Rank-Based System for cold-start scenarios.

Future Work

Explore NMF and hybrid approaches.

Test different values of k for top-N recommendations.

Consider additional metrics: MAE, coverage.

Tools & Technologies

Python: pandas, numpy, scikit-learn, surprise

EDA, Rank-Based, Collaborative Filtering (User-User, Item-Item, SVD)

Hyperparameter tuning and model evaluation

Conclusion

All models provide recommendations, but the Optimized SVD model stands out for prediction accuracy and handling sparse interactions, making it the recommended choice for this dataset.
