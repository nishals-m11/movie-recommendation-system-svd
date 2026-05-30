# Movie Recommendation System Using SVD

## Project Overview

This project implements a Movie Recommendation System using Singular Value Decomposition (SVD), a collaborative filtering technique widely used in recommendation systems such as Netflix, Amazon, Spotify, and YouTube.

The system analyzes user movie ratings and predicts personalized movie recommendations based on user preferences and rating patterns.

---

## Objectives

- Analyze movie and user rating datasets
- Perform Exploratory Data Analysis (EDA)
- Understand user rating behavior
- Build a recommendation engine using SVD
- Generate personalized movie recommendations
- Evaluate recommendation performance using RMSE

---

## Dataset Information

This project uses two datasets:

### 1. movies.dat
Contains movie details:
- Movie ID
- Movie Title
- Genres

### 2. ratings.dat
Contains user ratings:
- User ID
- Movie ID
- Rating
- Timestamp

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Surprise
- Google Colab

---

## Machine Learning Algorithm

### Singular Value Decomposition (SVD)

SVD is a collaborative filtering algorithm used in recommendation systems. It identifies hidden relationships between users and movies based on rating patterns and predicts movies users may enjoy.

---

## Exploratory Data Analysis (EDA)

The following analyses and visualizations were performed:

- Ratings Distribution Analysis
- Top Rated Movies
- Most Rated Movies
- Most Active Users
- User Rating Patterns
- Movie Popularity Analysis

---

## Model Evaluation

The recommendation system was evaluated using:

### RMSE (Root Mean Squared Error)

RMSE measures prediction error between actual ratings and predicted ratings.

Lower RMSE indicates better recommendation performance.

---

## Features

- Movie Recommendation System
- Personalized Recommendations
- User Preference Learning
- Collaborative Filtering
- Recommendation Prediction
- Data Visualization
- EDA Analysis

---

## Project Workflow

1. Import Libraries
2. Load Datasets
3. Explore Datasets
4. Data Preprocessing
5. Merge Movie & Rating Data
6. Exploratory Data Analysis
7. Train SVD Recommendation Model
8. Generate Movie Recommendations
9. Evaluate Model Performance
10. Insights & Conclusions

---

## Screenshots

### Ratings Distribution
![Ratings Distribution](screenshots/ratings_distribution_graph.png)

### Top Rated Movies
![Top Rated Movies](screenshots/top_rated_movies_graph.png)

### Most Rated Movies
![Most Rated Movies](screenshots/most_rated_movies_graph.png)

### RMSE Output
![RMSE Output](screenshots/rmse_output.png)

### Final Recommendations
![Final Recommendations](screenshots/final_recommendations.png)

---

## Sample Recommendations

The system successfully generated personalized movie recommendations such as:

- The Shawshank Redemption
- The Godfather
- Schindler's List
- Saving Private Ryan
- Silence of the Lambs

---

## Real-World Applications

Recommendation systems are widely used in:

- Netflix
- Amazon
- Spotify
- YouTube
- E-commerce Platforms
- Online Streaming Services

These systems improve user experience through personalized recommendations.

---

## Conclusion

This project successfully demonstrates the implementation of a Movie Recommendation System using Singular Value Decomposition (SVD).

The model effectively learns user preferences from historical movie ratings and generates personalized movie recommendations using collaborative filtering techniques.

This project highlights the importance of recommendation systems in modern AI-driven applications and demonstrates practical machine learning implementation for real-world problems.

---
