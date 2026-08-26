# Build an Analytics API using FastAPI + Time-series Postgres
Analytics API service with Python, FastAPI, and Time-series Postgres with TimescaleDB

# Analytics API
A scalable, high-performance API designed to track, store, and analyze event data efficiently. This project provides a robust backend foundation for event-driven analytics systems, making it easy to ingest and query data in real time.

*Original project structure inspired by [Coding for Entrepreneurs](https://github.com/codingforentrepreneurs/analytics-api)[cite: 2].*

## ✨ Features
* **Fast API Endpoints:** Built with [FastAPI](https://fastapi.tiangolo.com/) for asynchronous, high-speed request handling and automatic interactive documentation.
* **Data Modeling:** Utilizes [SQLModel](https://sqlmodel.tiangolo.com/) for intuitive, type-safe database interactions and seamless SQLAlchemy integration.
* **Lightning-Fast Package Management:** Powered by `uv` for near-instant virtual environment creation, deterministic dependency resolution, and rapid syncing[cite: 2].
* **Database Migrations (WIP):** Configured with Alembic to handle schema changes and data migrations safely over time[cite: 2].

## 🛠 Tech Stack
* **Language:** Python 3.13+
* **Framework:** FastAPI
* **ORM:** SQLModel / SQLAlchemy
* **Package Manager:** `uv`
* **Migrations:** Alembic

## 🚀 Getting Started

### Prerequisites
* Python 3.13 or higher installed.
* [`uv`](https://docs.astral.sh/uv/) installed on your system.

### Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone <your-github-repo-url>
   cd analytics-api



## Docker

- `docker build -t analytics-api -f Dockerfile.web .`
- `docker run analytics-api `

becomes

- `docker compose up --watch`
- `docker compose down` or `docker compose down -v` (to remove volumes)
- `docker compose run app /bin/bash` or `docker compose run app python` 