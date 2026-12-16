# Exercise 2.11 – Study Blocks

## Project overview

For this exercise, I used my own project called Study Blocks,
a small web application that I developed during Exercise 1.15.

The application helps students calculate the total duration
of their study sessions, including breaks between them.
It is implemented using HTML, CSS and JavaScript.

Original project:
https://github.com/anhelinaPriadko/devops-with-docker-basics/tree/main/1_15/app

## Development environment

I created a containerized development environment using
Docker Compose and the official nginx:alpine image.

In the original deployment, the application files were copied
into the Docker image during the build process. This meant
that updating the application required rebuilding the image.

For development, I configured a bind mount between the local
site directory and the Nginx document root inside the container.

The following configuration makes the source files available
inside the container:

```yaml
volumes:
  - ./site:/usr/share/nginx/html:ro
```

The read-only mount allows Nginx to serve the application
while preventing the container from modifying the source files.

The application is accessible locally on port 8085.

## How to run

Docker and Docker Compose are required.

From the root of the submission repository, run:

```bash
cd 2_11
docker compose up -d
```

Open http://127.0.0.1:8085 in a browser.

## Testing the development workflow

I changed the default focus session duration in
site/index.html from 25 to 30 minutes while the container
was running.

After refreshing the browser, the calculated total duration
changed from 1 hour and 55 minutes to 2 hours and 15 minutes.

The changes were visible without rebuilding the Docker image
or restarting the container.

I then restored the original default value.

## Benefits

- No local installation of Nginx is required.
- The development environment can be reproduced with one command.
- Source code changes are available immediately after refreshing.
- The web server runs in an isolated container.
- The application is accessible only from the local machine.

## Stopping the environment

```bash
docker compose down
```

The source files remain available on the host machine.
