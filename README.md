# Docker Hello Cloud

A simple Flask app containerised with Docker.

## Run with Docker
docker build -t docker-hello-cloud .
docker run -p 5000:5000 docker-hello-cloud

Then open http://localhost:5000

## Endpoints
- GET / — Hello message
- GET /health — Container health check
