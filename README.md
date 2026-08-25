# Movie Recommendation System

## 1. Project Title

**Movie Recommendation System**

A Streamlit and FastAPI application that helps users discover movies, view TMDB information, and receive similar-movie recommendations using a local TF-IDF model.

## 2. Description

This project combines a local machine learning recommendation engine with The Movie Database (TMDB) API. Users can browse trending and popular movies, search by keyword, open movie details, and view recommendations based on both movie similarity and genre.

The local recommendation engine uses TF-IDF features and cosine similarity from the movie metadata dataset. TMDB supplies current movie details, posters, ratings, release dates, and genre-based discovery results.

## 3. Features

- Browse trending, popular, top-rated, upcoming, and now-playing movies.
- Search TMDB movies by keyword.
- Display movie posters, release dates, ratings, genres, overview, and backdrops.
- Select a movie from search suggestions or result cards.
- Generate local TF-IDF recommendations from the movie metadata dataset.
- Generate genre-based recommendations from TMDB.
- Combine movie details, TF-IDF recommendations, and genre recommendations on one details page.
- FastAPI validation with Pydantic response models.
- CORS support for local Streamlit-to-FastAPI communication.
- Configurable API URL for local development and deployment.
- Automatically generated FastAPI documentation through Swagger UI.

## 5. Technologies Used

- **Python**: Application and machine learning language.
- **Streamlit**: Interactive frontend interface.
- **FastAPI**: Backend REST API.
- **Uvicorn**: ASGI server for FastAPI.
- **Requests**: HTTP calls from Streamlit to the backend.
- **HTTPX**: Asynchronous calls from FastAPI to TMDB.
- **Pandas**: Dataset loading and tabular data processing.
- **NumPy**: Numerical operations and similarity ranking.
- **SciPy**: Sparse TF-IDF matrix support.
- **Scikit-learn**: TF-IDF and cosine-similarity model artifacts.
- **python-dotenv**: Loading environment variables from `.env`.
- **TMDB API**: Movie search, details, images, and genre discovery.
- **Jupyter Notebook**: Data exploration and model preparation.

## 6. Project Structure

```text
movie-rec-main/
|
|-- app.py                    # Streamlit frontend
|-- main.py                   # FastAPI backend and recommendation routes
|-- movies_metadata.csv       # Movie metadata dataset
|-- movies.ipynb              # Data exploration and model preparation notebook
|-- df.pkl                    # Serialized movie DataFrame
|-- indices.pkl               # Serialized title-to-index mapping
|-- tfidf.pkl                 # Serialized TF-IDF vectorizer
|-- tfidf_matrix.pkl          # Serialized sparse TF-IDF matrix
|-- requirements.txt          # Python dependencies
|-- runtime.txt               # Python runtime version for deployment
|-- .env                     # Local secrets; do not commit
|-- .gitignore                # Ignored files and secrets
|-- README.md                 # Project documentation
```

## 7. Installation

### Prerequisites

- Python 3.11 or a compatible Python version.
- `pip`.
- A TMDB account and API key.

### Setup

1. Clone the repository:

```bash
git clone https://github.com/Abhishekr45/Movie-Recomendation-System.git
cd Movie-Recomendation-System
```

2. Create and activate a virtual environment.

Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS or Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

3. Install dependencies:

```bash
python -m pip install -r requirements.txt
```

4. Create a `.env` file in the project root and add the TMDB key described below.

5. Start the backend in one terminal:

```bash
uvicorn main:app --reload --port 8000
```

6. Start the frontend in a second terminal:

```bash
streamlit run app.py
```

Open `http://localhost:8501` in a browser. Confirm the backend is running by opening `http://localhost:8000/health`.

## 8. Environment Variables

Create a file named `.env` in the project root:

```env
TMDB_API_KEY=your_tmdb_api_key_here
```

The key is available from the TMDB account settings under **API**. Use the **API Key (v3 auth)** value.

Optional frontend configuration:

```env
MOVIE_API_BASE=http://127.0.0.1:8000
```

For a deployed Streamlit frontend, set `MOVIE_API_BASE` to the deployed FastAPI URL, for example:

```env
MOVIE_API_BASE=https://movie-rec-466x.onrender.com
```

Never commit `.env` or publish the TMDB key. If a key is exposed, revoke it and create a replacement in TMDB.

## 9. How It Works

1. Streamlit starts from `app.py` and sends HTTP requests to the FastAPI backend.
2. FastAPI loads `df.pkl`, `indices.pkl`, `tfidf_matrix.pkl`, and `tfidf.pkl` during application startup.
3. Home-feed and search requests call the TMDB API using `TMDB_API_KEY`.
4. When a user selects a movie, the backend retrieves its TMDB details.
5. The local title index finds the selected movie in the metadata dataset.
6. The TF-IDF matrix calculates cosine similarity between the selected movie and other movies.
7. The backend returns similar titles and enriches them with TMDB posters where available.
8. The backend also uses the selected movie's first genre to request additional recommendations from TMDB.
9. Streamlit renders the results as poster grids and movie detail sections.

## 10. API / Routes

| Method | Route                 | Purpose                                                                                                               |
| ------ | --------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `GET`  | `/health`             | Returns backend health status.                                                                                        |
| `GET`  | `/home`               | Returns a TMDB home feed. Query parameters: `category`, `limit`.                                                      |
| `GET`  | `/tmdb/search`        | Returns raw TMDB keyword search results. Query parameters: `query`, `page`.                                           |
| `GET`  | `/movie/id/{tmdb_id}` | Returns details for one TMDB movie.                                                                                   |
| `GET`  | `/recommend/genre`    | Returns recommendations based on a movie's first TMDB genre. Query parameters: `tmdb_id`, `limit`.                    |
| `GET`  | `/recommend/tfidf`    | Returns local TF-IDF recommendations. Query parameters: `title`, `top_n`.                                             |
| `GET`  | `/movie/search`       | Returns movie details plus TF-IDF and genre recommendations. Query parameters: `query`, `tfidf_top_n`, `genre_limit`. |

Interactive API documentation is available at `http://localhost:8000/docs` while the backend is running.

Example requests:

```text
http://localhost:8000/health
http://localhost:8000/home?category=popular&limit=24
http://localhost:8000/tmdb/search?query=batman
http://localhost:8000/recommend/tfidf?title=Toy%20Story&top_n=10
```

## 11. Challenges & Solutions

### Pickle and NumPy compatibility

The serialized files were created with a NumPy version that uses the `numpy._core` module path. Loading them with an older NumPy version can produce `ModuleNotFoundError: No module named 'numpy._core.numeric'`.

**Solution:** install the versions declared in `requirements.txt`, especially NumPy, SciPy, and scikit-learn. Use a clean virtual environment when possible.

### Remote API timeout

A deployed Render service may take time to wake up or may respond slowly while calling TMDB. This can cause Streamlit requests to time out.

**Solution:** local development now defaults to `http://127.0.0.1:8000`. Deployment can override this with `MOVIE_API_BASE`.

### Working-directory-dependent configuration

Starting Uvicorn from a different directory can prevent dotenv configuration from being found.

**Solution:** both applications load `.env` relative to their own source file.

### Missing local dataset titles

A TMDB title may not exactly match a title in the local dataset.

**Solution:** the backend normalizes titles and includes fallback handling so TMDB details can still be returned even when local TF-IDF recommendations are unavailable.

### External API dependency

Home feeds, search, and movie details depend on TMDB availability and a valid API key.

**Solution:** the backend reports HTTP errors clearly, while local TF-IDF recommendations remain available for titles found in the serialized dataset.

## 12. Results / Outcomes

- A complete two-tier movie recommendation application was created with a Streamlit frontend and FastAPI backend.
- The application supports both live TMDB discovery and local machine learning recommendations.
- The TF-IDF artifacts allow recommendations to be generated without retraining the model at runtime.
- The backend exposes documented REST endpoints with validation and health checking.
- The frontend is configured for reliable local development and can be pointed to a deployed backend through an environment variable.
- The project is ready for local demonstration and can be extended with authentication, caching, filtering, recommendation evaluation metrics, and automated tests.

## License and Data Attribution

This project uses movie data and images provided through TMDB. Review the [TMDB terms of use](https://www.themoviedb.org/terms-of-use) and attribution requirements before public deployment.
