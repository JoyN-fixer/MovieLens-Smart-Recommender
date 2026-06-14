# MovieLens-Smart-Recommender
Use of CF and CB for MovieLens Dataset to recommend 5 movies based on user ratings

Introduction

Recommender systems are widely used in platforms like Netflix, Amazon, and YouTube to suggest personalized content to users.
This project builds a movie recommendation system using the MovieLens dataset.
The system predicts user preferences and recommends the Top 5 movies a user is likely to enjoy.

Objective

The main objectives of this project are:
To analyze user-movie rating behavior
To build collaborative filtering models
To compare KNN and SVD algorithms
To generate personalized movie recommendations

Dataset Description

Files Used:
ratings.csv
movies.csv



4. Exploratory Data Analysis (EDA)

Key Observations:
No missing values in the dataset
Ratings mostly range from 3.0 to 4.5
Dataset is highly sparse
A small number of movies receive most ratings (popularity bias)

5. Data Preprocessing

Steps performed:
Loaded dataset using Pandas
Converted data using Surprise Reader
Created Surprise dataset format
Split data into:
80% Training
20% Testing

6. Models Used

6.1 KNNBaseline (Item-Based CF)
Uses similarity between movies
Finds similar items based on user ratings
Works well with sparse datasets

6.2 SVD (Matrix Factorization)
Learns hidden patterns (latent factors)
Captures user and movie embeddings
Reduces dimensionality of rating matrix

7. Model Evaluation
Baseline Results
Model	RMSE	MAE
KNN	  0.8806	0.6728
SVD	  0.8810	0.6775

Tuned Results
Model	RMSE	MAE
KNN (Tuned)	0.8571	0.6539
SVD (Tuned)	0.8615	0.6602

Final Model
✔ KNNBaseline performed best
✔ Selected as final recommendation model

8. Hyperparameter Tuning

SVD Best Parameters:
n_factors = 100
n_epochs = 30
lr_all = 0.01
reg_all = 0.1

KNN Best Configuration:
Pearson / Cosine similarity
Optimized k and min_k values

9. Recommendation System

Working:
Identify movies user has rated
Filter unseen movies
Predict ratings using trained model
Sort predictions
Return Top 5 movies

10. Insights
Users tend to rate movies they like more positively, showing a positive rating bias.
Dataset is clean and ready for modeling without preprocessing for missing data.
Both similarity-based and latent factor models are effective, but KNN performed best for this dataset.
System successfully captures user-specific preferences, not just popular movies.

11. Conclusion

This project successfully built a movie recommendation system using collaborative filtering techniques.

Key Achievements:
Built KNN and SVD models
Performed hyperparameter tuning
Compared model performance
Generated personalized recommendations

Final Outcome:
✔ KNNBaseline achieved the best performance
✔ System successfully recommends Top 5 movies
