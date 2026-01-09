# Backend Skeleton (FastAPI)

Purpose
- Provide a minimal, organized scaffold for the Task Management API backend (Python FastAPI) to accelerate implementation of the EXECUTION_PLAN.md.

Tech stack decisions
- Language: Python 3.11
- Framework: FastAPI
- Auth: JWT (library placeholder)
- DB: PostgreSQL (via SQLAlchemy or async drivers in later steps)

Project layout (recommended)
- backend/
  - src/
    - main.py                 # FastAPI app entry
    - models.py               # Pydantic models and ORM models (early)
    - auth.py                 # JWT authentication scaffolding
    - routers/
      - tasks.py                # Task CRUD endpoints scaffold
  - requirements.txt            # Core dependencies
  - Dockerfile                    # Multi-stage build skeleton
  - .dockerignore
- database/
  - init.sql                      # Initialization script for schema (existing)
- docker-compose.yml               # Orchestration of services (existing)
- nginx/
  - Dockerfile
  - nginx.conf
- prometheus/
  - prometheus.yml
- grafana/
  - dashboards/
    - api-dashboard.json

API contracts (skeleton)
- POST   /api/auth/register
- POST   /api/auth/login
- GET    /api/tasks
- POST   /api/tasks
- PUT    /api/tasks/{id}
- DELETE /api/tasks/{id}
- GET    /api/health

Important notes
- This is a skeleton. Concrete implementations of JWT, input validation, database connections, and error handling will be added in incremental steps.
- Ensure health checks and proper logging in later steps.

Example: skeleton code snippets

```python
# backend/src/main.py
from fastapi import FastAPI
from pydantic import BaseModel
from typing import List

app = FastAPI()

class Task(BaseModel):
    id: int | None = None
    title: str
    description: str | None = None
    completed: bool = False

# In-memory store for skeleton demonstration
_tasks: List[Task] = []

@app.get("/api/health")
def health():
    return {"status": "ok"}

@app.get("/api/tasks")
def get_tasks():
    return _tasks

```

How to use
- Copy this skeleton into the backend/src, implement concrete features, and wire into docker-compose services.
- Update README with actual deployment steps later.
