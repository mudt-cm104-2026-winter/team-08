# Architecture

![Our stack: browser, app, db and the volume](architecture.jpg)

Our stack is started with one command, `docker compose up -d`, and has two services.

**app**: our reading list (FastAPI). Its image is built from our `Dockerfile` and is called `olt11/team-08:stage-2` on Docker Hub. It publishes port 8080 on the laptop and listens on port 8000 inside the container, so the browser opens http://localhost:8080. `app/storage.py` keeps the books in the database instead of in memory.

**db**: Postgres 17 (`postgres:17-alpine`). It publishes no port: only `app` talks to it, inside the network Compose creates, at `db:5432`. Inside the app container, `localhost` would be the app container itself, so the service name `db` is used instead.

**Volume `db-data`**: Postgres keeps its data in `/var/lib/postgresql/data`, and that folder is the named volume `db-data`. So the books survive `docker compose down` and `up`. Only `docker compose down -v` deletes them.

**Configuration**: the password is only in `.env`, which is not committed. `compose.yaml` passes it to `db` (`POSTGRES_PASSWORD`) and to `app` (inside `DATABASE_URL`). Without `.env`, Compose stops with a message.

**Start order**: `depends_on` starts `db` before `app`. At the very first start Postgres needs a few seconds, and if `app` crashes because of that, `restart: on-failure` starts it again.