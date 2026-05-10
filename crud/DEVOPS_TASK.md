# DevOps Mission: Full-Stack Containerization

## 1. Objective
Containerize the "Inventory Hub" full-stack application and orchestrate it using Docker Compose. The goal is to create a robust, production-ready environment that can be deployed with a single command.

## 2. Technical Context
- **Backend**: A Flask-based CRUD API.
    - Path: `./backend`
    - Language: Python 3.11
    - Dependencies: Requires PostgreSQL and Redis.
    - Ports: Should listen on internal port `3000` (Gunicorn recommended).
- **Frontend**: A React-based dashboard built with Vite.
    - Path: `./frontend`
    - Language: Node 22 (Vite/Rolldown)
    - Deployment: Should be served via a optimized static server (e.g., Nginx).
    - Requirements: SPA routing support must be handled.

## 3. Requirements
1.  **Individual Containerization**:
    - Build a multi-stage Dockerfile for the **Backend** ensuring minimal image size.
    - Build a multi-stage Dockerfile for the **Frontend** to compile the site and serve via Nginx.
2.  **Centralized Orchestration**:
    - Create a root `docker-compose.yml` to manage:
        - **PostgreSQL**: Version 15+ (Alpine).
        - **Redis**: Version 7+ (Alpine).
        - **Backend**: Connecting to DB and Redis.
        - **Frontend**: Connecting to the Backend API.
3.  **Environment Management**:
    - Implement a parameterized configuration using a `.env` file.
    - Ports, database credentials, and service hosts should NOT be hardcoded in the Compose file.
4.  **Health Monitoring**:
    - Implement health checks for all services.
    - Use health status to manage dependency order (`depends_on`).
5.  **Documentation**:
    - Provide `.env.sample` files with the required variable names.

## 4. Tips for Success
- **Security**: Run application processes as non-root users where possible.
- **Efficiency**: Leverage `.dockerignore` to exclude `node_modules`, `__pycache__`, and binary data from the build context.
- **Port Mapping**: Map the Backend to `3002` and Frontend to `3003` on the host to avoid common local conflicts.
- **Persistence**: Ensure PostgreSQL data is persisted via volumes.

## 5. Constraints
- **Self-Sufficiency**: All configurations must be derived from the existing source code requirements.
- **Zero Hardcoding**: Every variable that could change across environments must be dynamic.
- **Robustness**: The stack must gracefully wait for database readiness before the backend attempts to connect.

---
**Status**: Ready for Implementation.
