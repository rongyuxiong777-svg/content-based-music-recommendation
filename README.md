# Content-Based Song Recommendation System

CS/DS 3262 Final Project, December 2026

## Project Overview

This project explores how song characteristics can be used to generate personalized music recommendations based on students' existing listening preferences. Our team developed a content-based recommendation system using genre, release era, and language as the primary features.

The dataset consists of 266 song submissions from 192 students, representing 258 unique songs and 10 original variables.

## Methodology

We cleaned and standardized the original survey data, resolved duplicate songs and inconsistent categorical labels, and constructed 30-dimensional song feature vectors using weighted one-hot encoding, multi-hot encoding, smoothed release-era encoding, and L2 normalization.

Student preference profiles were constructed by averaging the feature vectors of their previously submitted songs. Cosine similarity was then used to rank candidate songs and generate personalized Top-10 recommendations.

We compared three feature-weighting strategies against a popularity-based baseline using hide-one-song validation and Precision@10.

The three content-based approaches were:

- Equal Weights: genre, release era, and language were weighted equally.
- Genre-Focused: genre received twice the weight of release era and language.
- No Language: language was excluded from the similarity calculation.

The popularity-based baseline ranked songs by the number of students who submitted them.

## Results

| Method | Mean Precision@10 |
| --- | ---: |
| Equal Weights | 38.3% |
| Genre-Focused | 39.5% |
| No Language | 39.0% |
| Popularity Baseline | 21.4% |

Across 107 validation trials per method, the genre-focused approach achieved the highest mean Precision@10, representing an approximately 85% relative improvement over the popularity-based baseline.

The evaluation measures genre-based relevance rather than actual user satisfaction. The limited dataset size and musical attributes also restrict the generalizability of our results.

We conducted 107 hide-one-song validation trials for each of the four recommendation methods, resulting in 428 method evaluations across 34 eligible students.

Precision@10 was calculated as the proportion of the top 10 recommended songs that shared the genre of the hidden song.

## My Contributions

Rongyu (Alice) Xiong

I was responsible for problem formulation, initial data analysis, and establishing the project's coding framework.

- Loaded and examined the original dataset, standardized column names, and conducted descriptive statistical analysis.
- Constructed standardized song identifiers and identified 258 unique songs.
- Investigated missing values, duplicate submissions, inconsistent categorical labels, and multi-label variables.
- Analyzed student-level submission patterns and identified 34 students eligible for recommendation evaluation.
- Conducted preliminary analysis of genre, release era, and language to support subsequent feature engineering and recommendation development.
- Authored the Problem Statement and Data sections of the final project report.

## Tools and Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook.

## Data Availability

The original student survey dataset is not included in this repository for privacy reasons. Access to the original dataset is required to reproduce the full analysis.

This project was completed collaboratively by a four-member team as part of CS/DS 3262.

## Repository Contents

- `Final_project.ipynb`: Python implementation, data analysis, recommendation methods, and experimental results.
- `Final_Project_Report.pdf`: Full project report, including methodology, results, limitations, and individual team contributions.
