# Operations: running our stack

Our stack has two services: `app` (our reading list, image `olt11/team-08:stage-2`) and `db` (Postgres 17). The books are kept in the named volume `db-data`.

## Start from a fresh clone

    git clone https://github.com/mudt-cm104-2026-winter/team-08.git team-08-fresh
    cd team-08-fresh
    cp .env.example .env
    docker compose up -d

Put your own password in `.env` first (letters, digits and `-` only). Then open http://localhost:8080.

## Everyday commands

| What | Command |
|---|---|
| start (and build after a code change) | `docker compose up -d --build` |
| what is running | `docker compose ps` |
| also stopped services, with exit code | `docker compose ps -a` |
| logs of the app | `docker compose logs app` |
| stop, keep the books | `docker compose down` |
| stop and delete the books too | `docker compose down -v` (only for practice) |

## Use the image from Docker Hub instead of building it

    docker compose down
    docker image rm olt11/team-08:stage-2
    docker compose pull app
    docker compose up -d --no-build

## When something is broken

| You see | Why | What to do |
|---|---|---|
| `required variable POSTGRES_PASSWORD is missing a value` | no `.env` | `cp .env.example .env` |
| page shows an error, `ps` shows no `db` | the database is stopped | `docker compose ps -a`, then `docker compose start db` |
| `app` is `Exited` right after the first start | Postgres was not ready yet | nothing: `restart: on-failure` starts it again |
| `password authentication failed` | `.env` was changed after the first start; Postgres keeps the first password | put the old value back (practice only: `down -v`) |
| `port is already allocated` | another copy of the stack is running | `docker ps`, then `docker compose down` in that folder |
| old page after a code change | the container was not rebuilt | `docker compose up -d --build` |

## Never

- commit `.env`, or paste the output of `docker compose config` (it shows the password)
- delete or move the tag `stage-2`: write to the Teams channel instead