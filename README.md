# Notes API

A RESTful API built with FastAPI, SQLAlchemy, and PostgreSQL for creating and retrieving notes[span_2](start_span)[span_2](end_span).

## Run

```bash
docker start notes-db
cd ~/notes-api && source .venv/bin/activate
fastapi dev main.py
