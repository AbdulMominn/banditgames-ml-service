# Bandit Games Tic-Tac-Toe ML Service

A FastAPI service that provides move-policy and win-probability predictions for Tic-Tac-Toe.

## Overview

The service loads trained TensorFlow models and exposes HTTP endpoints for predictions. Training uses Parquet data and records runs with MLflow.

## Technology stack

- Python, FastAPI and TensorFlow
- MLflow
- Parquet and MinIO
- Docker Compose

## Local setup

Review the Compose configuration and provide the required model artifacts and local settings. Training data may need to be obtained from the configured MinIO service.

```bash
docker compose up --build -d
```

The Compose API mapping uses port 8001. Check the service logs and the health endpoint after startup.

## Project structure

- `src/api/` — HTTP routes and schemas
- `src/models/` — Model implementations
- `src/training/` — Training workflow
- `monitoring/` — Evaluation service

See [the technical README](technical-readme/Readme.md) for training, API examples and troubleshooting.
