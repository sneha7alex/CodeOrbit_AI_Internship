# Simple Recommendation System
**CodeOrbit Tech · AI Internship · Task 4**

## Aim
Recommend movies similar to a movie the user already liked (content-based recommendation).

## How it works
1. Each movie has a description (genres and a one-line story).
2. **TF-IDF** converts the descriptions into numbers and gives more weight to rare, meaningful words.
3. **Cosine similarity** compares every pair of movies and gives a score from 0 (nothing in common) to 1 (identical).
4. For a chosen movie, the other movies are sorted by score and the top 3 are recommended.
5. A heatmap shows the similarity between all 15 movies.

## Dataset
A small sample dataset of 15 movies, each with genres and a one-line story.

## Tools
Python, pandas, NumPy, scikit-learn, Matplotlib, Google Colab

## How to run
Open `CodeOrbit_Recommendation_System.ipynb` in Google Colab and click **Runtime → Run all**.

## Output
![output](recom_output1.png)
![output](recom_output2.png)

## Learnings
Learned how text can be turned into numbers with TF-IDF and how a similarity measure can be used to recommend items.
