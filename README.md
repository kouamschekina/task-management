# Task Management API System (Skeleton)

This repository contains a skeleton for a production-ready Task Management API System orchestrated with Docker Compose and multi-stage builds. It is designed to be extended into a full-featured system with monitoring, metrics, and robust security.

## Architecture overview
- Backend API: Python FastAPI with JWT-based authentication and CRUD endpoints for tasks.
- PostgreSQL: persistent data store with an initialization script.
- Redis: cache frequently accessed data and store sessions.
- Nginx: reverse proxy with TLS termination placeholder, rate limiting, and load balancing readiness.
- Prometheus: metrics collection for the API.
- Grafana: pre-configured dashboard for API metrics.

References:
- EXECUTION_PLAN.md
- backend/Dockerfile
- docker-compose.yml
- database/init.sql
- backend/SKELETON.md
- .env.example

## Project structure (high level)
- docker-compose.yml
- .env.example
- README.md
- backend/
  - Dockerfile (multi-stage)
  - .dockerignore
  - src/
  - requirements.txt
- nginx/
  - Dockerfile
  - nginx.conf
  - ssl/
- database/
  - init.sql
- prometheus/
  - prometheus.yml
- grafana/
  - dashboards/
- EXECUTION_PLAN.md
- SKELETON.md

## How to run locally
1) Copy configuration
- cp .env.example .env
- Update database and service URLs as needed in .env

2) Start the stack
- Run: docker-compose up -d
- This will start all services defined in docker-compose.yml

3) Access and endpoints
- Backend: http://localhost:8000
- API endpoints (examples):
  - POST /api/auth/register
  - POST /api/auth/login
  - GET /api/tasks
  - POST /api/tasks
  - PUT /api/tasks/:id
  - DELETE /api/tasks/:id
- Health endpoint: GET /api/health

Sample curl commands
- Register a user:
  curl -X POST -H "Content-Type: application/json" http://localhost:8000/api/auth/register -d '{"username":"test","password":"pass"}'
- Login to obtain JWT:
  curl -X POST -d 'username=test&password=pass' http://localhost:8000/api/auth/login

4) Extending the scaffold
- Implement real JWT authentication, input validation, and database integration in backend/src/main.py
- Wire Redis, TLS certificates in nginx, Prometheus, and Grafana configs as per EXECUTION_PLAN.md

## Development notes
- This is a scaffold. Replace in-memory and placeholder implementations with production-ready components: real database connections, proper error handling, and production-grade security.
- All containers should run as non-root users in production. Configure logging to stdout/stderr and implement graceful shutdown handlers.

## References and entry points
- backend/src/main.py
- docker-compose.yml
- backend/Dockerfile
- database/init.sql
- EXECUTION_PLAN.md
- README.md (this file)

For more details, see:
- [EXECUTION_PLAN.md](EXECUTION_PLAN.md)
- [backend/SKELETON.md](backend/SKELETON.md)
- [database/init.sql](database/init.sql)
- [backend/src/main.py](backend/src/main.py)
- [.env.example](.env.example)
