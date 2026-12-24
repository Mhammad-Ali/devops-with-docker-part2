# DevOps with Docker: Docker compose

My solutions to the Docker Compose part of [DevOps with Docker](https://courses.mooc.fi/org/uh-cs/courses/devops-with-docker) (University of Helsinki × Eficode). I completed this part with a [certificate of completion](https://courses.mooc.fi/certificates/validate/g33ej97unzi47k9).

## What's inside

| Folder | What I did |
|---|---|
| `2_01` | Compose file that bind-mounts a log file into a container |
| `2_02` | Compose file that runs a web server and publishes its port |
| `2_03-10` | The full example app in one Compose file: **frontend**, **Go backend**, **Redis** cache, **PostgreSQL** with a persistent volume, and an **Nginx** reverse proxy in front |
| `2_11` | Containerised development environment for my own FastAPI app: bind mount plus `uvicorn --reload`, so code changes appear without rebuilding |
| `example-app/` | The course's frontend and backend source used by the exercises |

## How the full app is wired (`2_03-10`)

```
Browser ─► Nginx :8000 ─┬─ /      ─► frontend :5001
                        └─ /api/  ─► backend :8080 ─┬─► Redis
                                                     └─► PostgreSQL (volume: ./database)
```

- Only Nginx publishes a port; every other service is reachable only inside the Compose network.
- The backend finds Redis and PostgreSQL by service name (`REDIS_HOST=redis`, `POSTGRES_HOST=db`).
- `depends_on` and `restart: unless-stopped` keep the services starting in order and recovering from crashes.

## Run it

```bash
cd 2_03-10
docker compose up --build
# open http://localhost:8000
```

## Tests

`tests/` holds shell and Playwright checks for each exercise; `.github/workflows/tests.yml` runs them on every push.

Part 1 (Dockerfiles): [devops-with-docker-part1](https://github.com/Mhammad-Ali/devops-with-docker-part1) · Part 3 (optimising images): [devops-with-docker-part3](https://github.com/Mhammad-Ali/devops-with-docker-part3)
