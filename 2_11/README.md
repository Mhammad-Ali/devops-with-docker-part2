# 2.11 Containerized development environment

Project: fastapi-hello (my own FastAPI app, also published as muhammadali077/fastapi-hello for exercise 1.15)

## What I did
I added a separate Docker Compose file, `docker-compose.dev.yaml`, for development:

    services:
      api:
        build: .
        command: uvicorn main:app --host 0.0.0.0 --port 8000 --reload
        ports:
          - 8000:8000
        volumes:
          - .:/app

- The project directory is bind-mounted into the container (`.:/app`), so code edits on my machine are visible inside the container immediately.
- The command is overridden to run uvicorn with `--reload`, so the server restarts automatically whenever I save a file. No rebuild is needed during development.
- The production Dockerfile and image are unchanged: the dev setup only overrides the command and adds the bind mount.

## How to use
    docker compose -f docker-compose.dev.yaml up

Then open http://localhost:8000, edit `main.py`, save, and refresh to see the change.

## Why
Python, FastAPI and all dependencies live only inside the container, so I don't need to install anything locally,
and the development environment matches the production image exactly.
