# Netflix Movies Analysis and Machine Learning

## Project Overview

This project analyzes the **Netflix Movies and TV Shows dataset** and applies machine learning techniques to explore patterns in Netflix content.

The goals of the project were to:

* explore the structure of the Netflix catalog
* analyze genres, countries and release trends
* perform feature engineering
* build a machine learning model to predict whether a title is intended for adult audiences

The project demonstrates a complete **Data Science workflow** from data exploration to model evaluation.

---

# Dataset

Dataset used in this project:

**Netflix Movies and TV Shows Dataset (Kaggle)**

The dataset contains information about Netflix titles including:

* title
* country
* release year
* rating
* duration
* genre
* description

Total records: **~8800 titles**

---

# Project Workflow

The project follows a standard Data Science pipeline:

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Cleaning
4. Feature Engineering
5. Machine Learning Modeling
6. Model Evaluation

---

# Exploratory Data Analysis

Several analyses were performed to better understand the dataset.

### Genre Distribution

![Genre Distribution](images/genre_distribution.png)

The dataset shows that **Dramas and International Movies are among the most common categories** on Netflix.

---

### Feature Correlation Heatmap

![Heatmap](images/heatmap.png)

The heatmap shows that the numerical features in the dataset have relatively weak correlations with each other, suggesting that each feature provides different information about the content.

---

# Feature Engineering

Several new features were created:

* **movie_age** – number of years since release
* **movie_duration_minutes** – duration of movies in minutes
* **tv_seasons** – number of seasons for TV shows

These features provide structured numerical information that can be used by machine learning models.

---

# Machine Learning Model

Two models were explored in this project.

## Baseline Model

A baseline model was built to classify:

**Movie vs TV Show**

Because movies have duration and TV shows have seasons, the model achieved perfect accuracy, demonstrating how strong signals in the dataset can make a problem trivial.

---

## Adult Content Prediction

A second model was created to predict whether a title is intended for **adult audiences**.

Adult content was defined as titles with ratings:

* TV-MA
* R
* NC-17

Features used by the model:

* movie_duration_minutes
* tv_seasons
* movie_age

Model used:

**Random Forest Classifier**

---

# Model Evaluation

The model achieved an accuracy of approximately:

**0.57**

This result is slightly better than a naive baseline (~0.54).

### Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

The confusion matrix shows that the model frequently misclassifies adult titles as non-adult content.

This indicates that the current features do not strongly capture the characteristics of adult content.

---

### Feature Importance

![Feature Importance](images/feature_importance.png)

Feature importance analysis shows that the model relies primarily on **content duration and number of seasons**, while movie age has a smaller influence.

---

# Technologies Used

The project was built using:

* Python
* pandas
* matplotlib
* seaborn
* scikit-learn

---

# Project Structure

Example repository structure:

netflix-data-science-project/

data/
notebooks/
images/
README.md
.gitignore

---

# How to Run the Project

1. Clone the repository

2. Install dependencies

pip install pandas matplotlib seaborn scikit-learn

3. Open the notebook

Run the notebook step by step to reproduce the analysis and machine learning model.

---

# Future Improvements

Possible improvements for the project include:

* using genre as a machine learning feature
* applying NLP techniques to the description column
* testing additional machine learning models
* improving feature engineering

---

# Author

Data Science portfolio project created as part of Python and Machine Learning practice.
