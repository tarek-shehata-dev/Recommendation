# Book Recommendation System

A content-based recommender: it suggests books similar to a given title using TF-IDF and cosine similarity on title, authors, categories and publication year.

## Files
- `books-recommendation-system.py`: analysis and model walkthrough
- `Flask_API.py`: API with a `/recommend` endpoint
- `data.csv`: books data

## How to run
    pip install -r requirements.txt
    python Flask_API.py

Then open `http://127.0.0.1:5000/recommend?book_name=Gilead`
