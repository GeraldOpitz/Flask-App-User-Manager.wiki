# Quick Start with Docker

You can run the **User Manager** app using Docker and Docker Compose with just a few steps.

---

## 1. Build and Run with Docker Compose

Make sure you have **Docker** and **Docker Compose** installed, then run:

bash
docker-compose up --build

This will:

Build the Docker image from the Dockerfile

Start the web service defined in docker-compose.yml

Map port 5000 on your host to port 5000 in the container

Mount the project folder for live code updates

## 2. Access the App

Open your browser and go to:

http://localhost:5000


You should see the User Manager running inside the Docker container.

## 3. Stop the Container

Press CTRL+C in the terminal where Docker Compose is running, or run:

docker-compose down


This stops and removes the container.

## 4. Notes

The Dockerfile uses Python 3.10-slim and installs dependencies from requirements.txt

The project directory is mounted inside the container (.:/app) for easy development

Any changes in the source code will be reflected immediately without rebuilding the image
