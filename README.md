# DevOps Project 4 - Docker Containerization

## Objective
This project demonstrates how to containerize a Python Flask application using Docker.

## Files
- app.py
- requirements.txt
- Dockerfile
- .dockerignore
- README.md

## Build Docker Image

docker build -t devops-project4 .

## Run Docker Container

docker run -p 5000:5000 devops-project4

## Test

Open:

http://127.0.0.1:5000

Output:

Hello from Docker!