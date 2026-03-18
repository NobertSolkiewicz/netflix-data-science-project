# Netflix Movies Analysis and Machine Learning

## Project Overview

This project analyzes the **Netflix Movies and TV Shows dataset** using Python and applies machine learning techniques to explore patterns in Netflix content.

The goal of the project was to:

* understand the structure of the Netflix catalog
* analyze genres, countries and content duration
* build a machine learning model to predict whether a title is intended for adult audiences

The project demonstrates a full **Data Science workflow**, including data exploration, cleaning, feature engineering and machine learning modeling.

---

# Dataset

Dataset used in this project:

Netflix Movies and TV Shows Dataset (Kaggle)

The dataset contains information about Netflix titles, including:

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

The project follows a typical Data Science pipeline:

1. Data Loading
2. Exploratory Data Analysis (EDA)
3. Data Cleaning
4. Feature Engineering
5. Machine Learning Modeling
6. Model Evaluation

---

# Exploratory Data Analysis

Several analyses were performed to better understand the dataset.

Key analyses included:

* Genre distribution
* Content production by country
* Number of titles released per year
* Movie duration distribution
* Correlation heatmap of numerical features

### Key Insights

Some important observations from the dataset:

* Drama and International Movies are among the most common genres.
* The United States produces the largest number of Netflix titles.
* Netflix content increased significantly after 2015.
* Most movies have a duration between **90 and 110 minutes**.

---

# Feature Engineering

Several new features were created to improve the dataset:

* **movie_age** – number of years since release
* **movie_duration_minutes** – duration of movies in minutes
* **tv_seasons** – number of seasons for TV shows

These features allowed the machine learning model to use structured numerical information.

---

# Machine Learning Model

Two models were explored in this project.

### Baseline Model

A baseline model was created to classify:

**Movie vs TV Show**

Due to strong signals in the dataset (movies have duration, TV shows have seasons), the model achieved perfect accuracy.

This highlighted the importance of careful feature selection.

---

### Adult Content Prediction

A second model was built to predict whether a title is intended for adult audiences.

Adult content was defined as titles with ratings:

* TV-MA
* R
* NC-17

The model used the following features:

* movie_duration_minutes
* tv_seasons
* movie_age

Model used:

**Random Forest Classifier**

---

# Model Evaluation

The model achieved an accuracy of approximately:

**0.57**

This is slightly better than the baseline accuracy (~0.54).

The confusion matrix shows that the model tends to misclassify adult content as non-adult content.

This suggests that the current features do not strongly capture the characteristics of adult content.

Additional features such as **genre or textual data** would li
