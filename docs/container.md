# Our app in a container

## Why does the app run in a container at all?

Without a container, everyone who wants to run our app needs the right Python version and has to install the right packages first. On every laptop this goes slightly different. A container packs the app together with Python and all its packages into one image. That image runs the same way on every computer that has Docker, so "it works on my laptop" is no longer a problem. It is also the first step towards running the app together with a database in stage 2.

## Which base image, and why that one?

We use `python:3.12-slim`. It is the official Python image, so it is maintained and gets security updates. The `slim` variant leaves out tools we do not need, which makes the image much smaller and faster to download. We pin the version to 3.12 instead of using `latest`, so the image does not suddenly change when a new Python version comes out. Our app needs Python 3.10 or newer, so 3.12 fits.

## What does each step in our Dockerfile achieve?

`WORKDIR /srv` gives the app its own folder inside the container, so all following steps happen there.

We first copy only `requirements.txt` and install the packages, and only then copy our code. Docker remembers each step. As long as `requirements.txt` does not change, the next build reuses the installed packages and only copies the new code, which makes rebuilding much faster. `--no-cache-dir` keeps pip's download cache out of the image, so it stays smaller.

`COPY app/ app/` copies only the app folder. Everything else, like `.git` and our virtual environment, stays outside, also thanks to `.dockerignore`.

`EXPOSE 8000` documents that the app listens on port 8000 inside the container.

The `CMD` starts the app with uvicorn. `--host 0.0.0.0` is important: by default uvicorn only listens inside the container itself, and then nobody outside could reach the page. With `0.0.0.0` it accepts connections from outside, so `docker run -p 8080:8000` can forward port 8080 on the laptop to port 8000 in the container.