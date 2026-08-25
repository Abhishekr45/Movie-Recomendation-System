# 🎬 Movie Recommendation System

An intelligent machine learning-based movie recommendation engine that suggests movies based on content similarity using TF-IDF and TMDB API integration.

## 📋 About the Project

This project is a **content-based movie recommendation system** that leverages machine learning algorithms to provide personalized movie suggestions.

**What it does:**

- Searches and retrieves movie information from The Movie Database (TMDB) API
- Analyzes movie metadata (plots, genres, cast, etc.) using TF-IDF vectorization
- Recommends similar movies based on cosine similarity
- Provides genre-based recommendations
- Displays rich movie details with posters, ratings, and overviews

**What problem it solves:**

- Movie discovery is challenging with millions of titles available
- Users often struggle to find movies matching their preferences
- Manual browsing is time-consuming and inefficient
- This system automates personalized recommendations based on movie content

**Why it was built:**

- To demonstrate practical ML application in recommendation systems
- To provide a user-friendly interface for movie discovery
- To integrate real-world APIs with machine learning algorithms
- To showcase full-stack development with Python, FastAPI, and Streamlit

## ✨ Features

- 🔍 **Smart Movie Search** - Find movies by title or description
- 💡 **Content-Based Recommendations** - Get suggestions using TF-IDF similarity analysis
- 🎭 **Genre-Based Filtering** - Discover movies within specific genres
- 🎞️ **Rich Movie Details** - View posters, ratings, release dates, and plot overviews
- ⚡ **Fast API Backend** - RESTful API with async support for high performance
- 🎨 **Modern Web Interface** - Clean, responsive Streamlit frontend
- 📊 **Real-Time Data** - Integrated with TMDB API for current movie database
- 🚀 **Production Ready** - Deployed on Render with CORS support

## 🛠️ Technologies Used

| Technology               | Purpose                                          |
| ------------------------ | ------------------------------------------------ |
| **Python 3.11.9**        | Core programming language                        |
| **FastAPI**              | Backend REST API framework                       |
| **Streamlit**            | Frontend web application                         |
| **scikit-learn**         | TF-IDF vectorization and similarity calculations |
| **pandas**               | Data manipulation and analysis                   |
| **numpy**                | Numerical computations                           |
| **httpx**                | Async HTTP client                                |
| **TMDB API**             | Movie database and metadata                      |
| **Uvicorn**              | ASGI server for FastAPI                          |
| **Seaborn & Matplotlib** | Data visualization                               |
| **NLTK**                 | Natural language processing                      |

## 📂 Project Structure

```text
Movie/
│
├── main.py                 # FastAPI backend application
├── app.py                  # Streamlit frontend application
├── Movie.ipynb            # Jupyter notebook for data analysis
│
├── df.pkl                 # Pickled movie dataframe
├── indices.pkl            # Movie indices for lookup
├── tfidf_matrix.pkl       # TF-IDF matrix for similarity
├── tfidf.pkl              # TF-IDF vectorizer object
│
├── movies_metadata.csv    # Movie dataset
├── requirements.txt       # Python dependencies
├── runtime.txt            # Python version specification
│
├── .env                   # Environment variables (not in repo)
├── .gitignore            # Git ignore file
└── README.md             # This file
```

## ⚙️ Installation

### Prerequisites

- Python 3.11.9 or higher
- pip (Python package manager)
- TMDB API key (free from [https://www.themoviedb.org/settings/api](https://www.themoviedb.org/settings/api))

### Steps

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd Movie
   ```

2. **Create a virtual environment**

   ```bash
   # Windows
   python -m venv .venv
   .venv\Scripts\activate

   # macOS/Linux
   python -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**

   ```bash
   # Create a .env file in the root directory
   echo TMDB_API_KEY=your_api_key_here > .env
   ```

   - Get your API key from [TMDB API Settings](https://www.themoviedb.org/settings/api)

5. **Run data preprocessing (if needed)**
   - Open `Movie.ipynb` in Jupyter and execute cells to generate pickle files

## 🚀 How to Run

### Run the Backend API

```bash
# Activate virtual environment first
python -m uvicorn main:app --reload
```

- API will be available at `http://127.0.0.1:8000`
- API documentation at `http://127.0.0.1:8000/docs`

### Run the Frontend Application

```bash
# In a new terminal, with virtual environment activated
streamlit run app.py
```

- Streamlit app will open at `http://localhost:8501`

### Both Services Running

- Backend: `http://127.0.0.1:8000` (FastAPI)
- Frontend: `http://localhost:8501` (Streamlit)
- Production: `https://movie-recommendation-p5sh.onrender.com/`

## 📊 Project Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Streamlit Frontend (app.py)              │
│  ├─ Movie Search Interface                                  │
│  ├─ Movie Details Display                                   │
│  └─ Recommendation Results                                  │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTP Requests
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                   FastAPI Backend (main.py)                 │
│  ├─ /search - Movie search endpoint                         │
│  ├─ /recommendations - Get similar movies                   │
│  ├─ /genres - Genre-based recommendations                   │
│  └─ /details - Movie details from TMDB                      │
└──────────────────┬──────────────────────────────────────────┘
                   │ API Calls
                   ▼
┌─────────────────────────────────────────────────────────────┐
│                      ML Engine                              │
│  ├─ TF-IDF Vectorizer (tfidf.pkl)                          │
│  ├─ Movie Metadata DataFrame (df.pkl)                       │
│  ├─ Movie Indices Mapping (indices.pkl)                     │
│  └─ Cosine Similarity Matrix (tfidf_matrix.pkl)            │
└──────────────────┬──────────────────────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────────────────────┐
│                      Data Sources                           │
│  ├─ TMDB API - Real-time movie metadata                     │
│  └─ movies_metadata.csv - Training dataset                  │
└─────────────────────────────────────────────────────────────┘
```

### Workflow

1. **User Input** → User searches for a movie in Streamlit frontend
2. **Search Query** → Streamlit sends search request to FastAPI backend
3. **TMDB Lookup** → FastAPI queries TMDB API for movie details
4. **ML Processing** → Backend loads TF-IDF model and calculates similarity scores
5. **Recommendations** → System generates list of similar movies using cosine similarity
6. **Display Results** → Streamlit renders recommendations with movie posters and details

### Key Algorithms

- **TF-IDF (Term Frequency-Inverse Document Frequency)**: Converts movie metadata into numerical vectors
- **Cosine Similarity**: Measures similarity between movie vectors (0 to 1 scale)
- **Content-Based Filtering**: Recommends movies similar to the one selected by the user

## 📈 Model Details

| Component             | Description                                        |
| --------------------- | -------------------------------------------------- |
| TF-IDF Vectorizer     | Converts movie plots and metadata into vectors     |
| Similarity Score      | Cosine similarity between movie vectors (0-1)      |
| Top-K Recommendations | Returns top 10-20 similar movies                   |
| Feature Engineering   | Uses title, genres, overview, and cast information |

## 🔧 Configuration

### Environment Variables (.env)

```env
TMDB_API_KEY=your_api_key_here
```

### API Configuration (main.py)

- FastAPI title: "Movie Recommender API"
- Version: "1.0"
- CORS enabled for cross-origin requests
- Async HTTP client with 20-second timeout

## 📝 API Endpoints

### Search Movie

```
GET /search?query=inception
```

Response: Movie details + TF-IDF recommendations + Genre recommendations

### Get Movie Details And API / Routes

Method Route Purpose
GET /health Returns backend health status.
GET /home Returns a TMDB home feed. Query parameters: category, limit.
GET /tmdb/search Returns raw TMDB keyword search results. Query parameters: query, page.
GET /movie/id/{tmdb_id} Returns details for one TMDB movie.
GET /recommend/genre Returns recommendations based on a movie's first TMDB genre. Query parameters: tmdb_id, limit.
GET /recommend/tfidf Returns local TF-IDF recommendations. Query parameters: title, top_n.
GET /movie/search Returns movie details plus TF-IDF and genre recommendations. Query parameters: query, tfidf_top_n, genre_limit.
Interactive API documentation is available at http://localhost:8000/docs while the backend is running

### Get Recommendations

```
GET /recommendations?movie_id=123
```

Response: List of similar movies with similarity scores

## 🚢 Deployment

This project is deployed on **Render**:

- **Production URL**: https://movie-recommendation-p5sh.onrender.com/
- **Runtime**: Python 3.11.9
- **Build Command**: `pip install -r requirements.txt`
- **Start Command**: `uvicorn main:app --host 0.0.0.0`

### Deploy Your Own

1. Push code to GitHub
2. Connect Render to your GitHub repository
3. Set TMDB_API_KEY environment variable in Render settings
4. Deploy!

## 📚 Data

- **Dataset**: movies_metadata.csv (TMDB dataset)
- **Size**: Thousands of movies with metadata
- **Features**: Title, genres, overview, cast, release date, ratings
- **Preprocessing**: Cleaning, vectorization, and model training (see Movie.ipynb)

## 🎯 Usage Examples

### Example 1: Find Similar Movies

1. Open Streamlit app
2. Search for "Inception"
3. View movie details and recommendations
4. Explore similar sci-fi movies

### Example 2: Genre Exploration

1. Select a movie
2. View genre-based recommendations
3. Discover movies in the same genre

### Example 3: API Integration

```python
import requests

response = requests.get(
    "http://127.0.0.1:8000/search",
    params={"query": "Avatar"}
)
recommendations = response.json()["tfidf_recommendations"]
```

## 🔍 Troubleshooting

| Issue                  | Solution                                                   |
| ---------------------- | ---------------------------------------------------------- |
| TMDB_API_KEY missing   | Create `.env` file and add your TMDB API key               |
| Pickle files not found | Run `Movie.ipynb` to generate model files                  |
| CORS errors            | Backend CORS middleware is configured for all origins      |
| Slow recommendations   | Check pickle file sizes; consider optimizing TF-IDF matrix |

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Live Demo

https://movie-recomendation-system-fiwzlfxrcrpbrarmabgjqp.streamlit.app/
