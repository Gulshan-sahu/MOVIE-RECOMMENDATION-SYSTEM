# movie-recommender-system-tmdb-dataset
A content based movie recommender system using cosine similarity
# 🎬 Movie Recommender System

A Content-Based Movie Recommendation System built using Python, Machine Learning, and Streamlit. This application recommends movies similar to a user's selected movie by analyzing movie metadata, including genres, keywords, storyline, cast, and director.

## 📌 Project Overview

The Movie Recommender System helps users discover movies based on their interests. It uses Natural Language Processing (NLP) techniques and cosine similarity to identify movies with similar characteristics.

Users can select a movie from the available collection and receive five similar movie recommendations along with their posters.

## ✨ Features

- Search and select movies from the available dataset.
- Get the top 5 similar movie recommendations.
- Content-based filtering for personalized recommendations.
- Movie similarity calculation using Cosine Similarity.
- Interactive web interface built with Streamlit.
- Movie posters fetched using the TMDB API.
- Data preprocessing and feature extraction using Python.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computing |
| Scikit-learn | Machine Learning |
| NLTK | Natural Language Processing |
| Streamlit | Web Application |
| TMDB API | Movie Poster Fetching |
| Pickle | Model and Data Storage |
| Git & GitHub | Version Control |

## ⚙️ How It Works

1. **Data Collection:** Uses TMDB movie metadata and credits datasets.
2. **Data Preprocessing:** Cleans the dataset and extracts relevant movie information.
3. **Feature Engineering:** Combines genres, keywords, overview, cast, and director into a single text-based feature called `tags`.
4. **Text Vectorization:** Converts text data into numerical vectors using CountVectorizer.
5. **Similarity Calculation:** Uses Cosine Similarity to calculate similarities between movies.
6. **Recommendation:** Identifies and displays the five most similar movies.
7. **Web Application:** Streamlit provides an interactive interface for movie selection and recommendations.

## 📂 Dataset

The project uses the TMDB 5000 Movie Dataset.

Dataset Link: https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata

## 🚀 Installation & Setup

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Navigate to the project directory**

```bash
cd Movie-Recommender-System
```

**3. Install the required libraries**

```bash
pip install -r requirements.txt
```

**4. Run the application**

```bash
streamlit run app.py
```

**5. Open the application**

Open the local URL displayed in your terminal to access the application.

## 📊 Recommendation Technique

This project uses **Content-Based Filtering**, which recommends movies based on similarities in their content and metadata.

Cosine Similarity is used to measure the similarity between movie vectors.

The system recommends movies based on features such as:

- Genres
- Keywords
- Movie Overview
- Cast
- Director

## 🎯 Future Improvements

- Add collaborative filtering.
- Improve recommendation accuracy.
- Include user ratings and reviews.
- Add advanced movie search and filtering.
- Improve the user interface and user experience.

## 📚 Learning Resources

This project is based on the following educational tutorial:

[Movie Recommender System Project – CampusX](https://www.youtube.com/watch?v=1xtrIEwY_zY)

Original project reference: https://github.com/campusx-official/movie-recommender-system-tmdb-dataset

## 👨‍💻 Author

**Gulshan Sahu**

GitHub: https://github.com/Gulshan-sahu

---

⭐ If you find this project interesting, consider giving it a star!
