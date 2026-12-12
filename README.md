# Abstract

Academic study and literature assistant featuring a REST API backend (`FastAPI`), relational `SQL` persistence, automated testing (`Pytest`), structured AI summaries, and step-by-step documentation designed for learning and teaching core software engineering concepts.

## Project Structure

- `backend/` — FastAPI application, SQLAlchemy models, Pydantic schemas, AI service layer, and Pytest suite.
- `frontend/` — Web client interface (and future foundation for cross-platform desktop packaging).
- `docs/` — Architecture notes, SQL schema breakdown, and learning guides.

## Local Setup (Backend)

1. `cd backend`
2. `python3 -m venv .venv`
3. `source .venv/bin/activate`
4. `pip install -r requirements.txt`
5. `cp ../.env.example ../.env`
6. `uvicorn app.main:app --reload`
