# 14 — Containerize with a Local Development Workflow

[← All 17 DevOps projects](https://github.com/haroonhaider-code/devops-projects)

Project 04 containerized the app for deployment. This one makes Docker
pleasant for daily development: code changes reload without rebuilding
the image, and the database is one command away.

## Files

- `docker-compose.yml` — production-like base: app + database.
- `docker-compose.override.yml` — dev-only changes Compose merges in
  automatically: source bind-mount, debug port, dev environment.
- `.dockerignore` — keeps build context small and secrets out.
- `Dockerfile` + `app/main.py` — a tiny placeholder app so the workflow
  runs end to end; swap in your real stack and start command.

## Prerequisites

- Docker with the Compose plugin
- Replace the placeholder database password in `docker-compose.yml` for anything beyond a local lab

## Daily workflow

```bash
docker compose up          # dev mode (override applied automatically)
# edit code -> app reloads via the bind mount
docker compose down        # stop, keep data
docker compose down -v     # stop and wipe the dev database
docker compose -f docker-compose.yml up   # production-like, no override
```

## What I learned

- The override file is the trick: one base file that stays honest for
  production, dev conveniences layered on top, never mixed in.
- Bind mounts are for development only. Shipping them to production
  means the image no longer contains the code you tested.
- A good `.dockerignore` is a security control, not just speed: it
  stops `.env` and `.git` from entering the image.

## About this project

This is a hands-on learning build by **Haroon Haider** (Network &
Infrastructure Engineer @ FAST NUCES), created by following the
[techntricks/mdevops-projects](https://github.com/techntricks/mdevops-projects)
project series, with my own starter code, notes, and configuration written
from scratch. It is one of 17 projects in the
[DevOps Projects index](https://github.com/haroonhaider-code/devops-projects).

Replace every placeholder (account IDs, image names, domains, key pairs,
hostnames) with your own lab values before running anything. No real
credentials are stored in this repository.

[Portfolio](https://haroonhaider.cv/) ·
[LinkedIn](https://www.linkedin.com/in/haroonhaider-it) ·
[GitHub](https://github.com/haroonhaider-code)
