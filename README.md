# Semantic Search Project

This project implements a semantic search engine using Python. It leverages state-of-the-art NLP models to encode text into embeddings and provides a web API for searching semantically similar documents.

## Features

- Sentence embedding using transformer models
- Fast vector search with FAISS
- RESTful API with FastAPI

## Setup

1. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

2. **Run the API server:**
   ```bash
   uvicorn main:app --reload
   ```

## Usage

- Add documents to the index
- Query for semantically similar documents via the API

## Project Structure

- `main.py`: API entry point (to be implemented)
- `requirements.txt`: Python dependencies
- `README.md`: Project documentation

## License

MIT
# semantic-search
