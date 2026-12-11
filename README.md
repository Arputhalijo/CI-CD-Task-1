Node.js CI/CD Pipeline with Docker and GitHub Actions

Project Overview

This project demonstrates an automated CI/CD pipeline for a Node.js application using Docker, GitHub Actions, and Docker Hub.

Whenever code is pushed to the GitHub repository, GitHub Actions automatically builds the Docker image and pushes it to Docker Hub.

Technologies Used

* Node.js
* Docker
* Docker Hub
* Git
* GitHub
* GitHub Actions
* YAML

Project Architecture

Developer → GitHub Repository → GitHub Actions → Docker Build → Docker Hub → Docker Container

Project Structure

task-1/
├── .github/
│   └── workflows/
│       └── main.yml
├── .dockerignore
├── Dockerfile
├── package.json
├── server.js
└── README.md

Application Output

Hello! My DevOps CI/CD Pipeline is working!

Docker Image

Docker Hub Repository:

https://hub.docker.com/repository/docker/arputhalijo/nodejs-demo-app/general

Image:

arputhalijo/nodejs-demo-app:latest

Run Locally

Clone the repository:

git clone https://github.com/Arputhalijo/CI-CD-Task-1.git

Navigate to the project:

cd CI-CD-Task-1

Build the Docker image:

docker build -t nodejs-demo-app .

Run the container:

docker run -d -p 3000:3000 --name nodejs-container nodejs-demo-app

Open:

http://localhost:3000

Run Using Docker Hub Image

Pull the image:

docker pull arputhalijo/nodejs-demo-app:latest

Run the container:

docker run -d -p 3000:3000 --name nodejs-container arputhalijo/nodejs-demo-app:latest

CI/CD Workflow

1. Developer pushes code to GitHub.
2. GitHub Actions automatically triggers the workflow.
3. Docker Buildx prepares the Docker build.
4. GitHub Actions authenticates with Docker Hub using repository secrets.
5. Docker image is built.
6. Image is pushed to Docker Hub.

GitHub Repository

https://github.com/arputhalijo-coder/CI-CD-Task-1

Author

Gopi Krishnan

Project: Node.js CI/CD Pipeline using Docker and GitHub Actions.