🎬 Hybrid Movie Recommendation System

A Hybrid Movie Recommendation System built using the MovieLens (ml-latest-small) dataset.
This project combines:

Content-Based Filtering

Collaborative Filtering

Matrix Factorization (SVD)

Hybrid Recommendation Approach

The goal is to improve recommendation accuracy and handle cold-start problems effectively.

📌 Project Overview

Recommendation systems are widely used in platforms like:

Netflix

Amazon

YouTube

This project demonstrates how to build a hybrid recommendation model by combining multiple filtering techniques.

📂 Dataset

The project uses the MovieLens ml-latest-small dataset provided by:

GroupLens Research

Dataset Details:

100,836 ratings

610 users

9,742 movies

Ratings scale: 1 to 5

Main Columns:
Column	Description
userId	Unique user ID
movieId	Unique movie ID
rating	Rating given by user (1–5)
timestamp	Time of rating
genres	Movie genres
🛠 Technologies Used

Python

Pandas

NumPy

Scikit-learn

Surprise Library (for SVD)

Matplotlib / Seaborn

⚙️ Project Workflow
1️⃣ Data Preprocessing

Load ratings and movies datasets

Merge datasets

Handle missing values

Convert genres into numerical format

Create user-item matrix

2️⃣ Exploratory Data Analysis (EDA)

Ratings distribution

Most popular movies

Most active users

Sparsity analysis

3️⃣ Content-Based Filtering
Method:

Applied TF-IDF Vectorizer on movie genres

Calculated Cosine Similarity between movies

Recommended movies similar to user’s liked movies

Advantages:

✔ Works for new movies
✔ No dependency on other users

Limitations:

✖ Limited personalization

4️⃣ Collaborative Filtering
Memory-Based Approach

User-User Similarity

Item-Item Similarity

Model-Based Approach (Matrix Factorization)

Implemented Singular Value Decomposition (SVD) to decompose the user-item matrix into latent factors.

This helps discover hidden features such as:

Action preference

Comedy interest

Romance patterns

📊 Model Evaluation

Evaluation Metrics Used:

RMSE (Root Mean Square Error)

MAE (Mean Absolute Error)

SVD Performance:

RMSE: 3.1669
MAE: 2.9571

Lower error indicates better prediction accuracy.

🔄 Hybrid Recommendation System

A weighted hybrid approach was implemented:

Hybrid Score = α × Content Score + (1 − α) × Collaborative Score

This improves:

Accuracy

Diversity

Robustness

❄️ Cold-Start Problem Handling
🔹 New User

Recommend popular movies

Ask onboarding preferences

Use content-based filtering

🔹 New Movie

Use genre similarity

Recommend to similar users

📈 Results
Model	Strength
Content-Based	Works for new items
Collaborative	Learns user behavior
SVD	Best prediction accuracy
Hybrid	Balanced and robust

SVD performed better than basic collaborative filtering in prediction tasks.

🚀 Future Improvements

Hyperparameter tuning

Deep Learning models

Neural Collaborative Filtering

Larger datasets

Precision@K and Recall@K evaluation

Cross-validation

📌 How to Run the Project
# Clone repository
git clone https://github.com/yourusername/hybrid-movie-recommender.git

# Install dependencies
pip install -r requirements.txt

# Run notebook
jupyter notebook hybride-rec-system.ipynb

Author

Wasim Ul Haq

Machine Learning & Ai engineer
