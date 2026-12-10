# Market-basket analysis of actors in the IMDB Top 1000

Project for the course **Algorithms for Massive Data** (Università degli Studi di Milano, M.Sc. in Data Science for Economics).

## Aim

Each movie of the [IMDB Top 1000 dataset](https://www.kaggle.com/datasets/harshitshankhdhar/imdb-dataset-of-top-1000-movies-and-tv-shows) is treated as a basket, and the actors listed in it (`Star1`–`Star4`) are the items. The goal is to find the groups of actors that frequently appear together, using algorithms designed to scale to large datasets.

## What the notebook does

- Explores and cleans the data, and builds one basket of actors per movie.
- Chooses the support threshold (*s* = 3 movies, 0.3% of the baskets).
- Implements three frequent-itemset algorithms in **PySpark**: **A-Priori**, **PCY** and **SON**.
- Checks that all three return exactly the same result as a complete count of the itemsets.
- Tests their scalability on replicated datasets of up to 1,000,000 baskets.

## How to run

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Tauriel790/Market-basket-analysis/blob/main/market_basket_analysis_amd.ipynb)

Click the badge above to open the notebook in Google Colab, select Runtime → Run all, and enter your own Kaggle username and API key when asked (a free Kaggle account is needed; the credentials are not stored in the notebook). The dataset is downloaded automatically.

Environment used: Python 3.13 (Colab default), PySpark / Spark 4.0.5 and OpenJDK 21 (both installed by the notebook).

## Report

The full report is available here: [Market_basket_analysis_Villa_49117A.pdf](Market_basket_analysis_Villa_49117A.pdf)
