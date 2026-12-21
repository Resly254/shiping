Sample Python Project – Docker CI/CD

A sample Python project demonstrating Python packaging, Docker containerization, and automated Docker image publishing using GitHub Actions.

Project Overview

This project is based on the "PyPA Sample Project" (https://github.com/pypa/sampleproject).

It demonstrates how a Python application can be packaged, containerized, and published to Docker Hub through a CI/CD pipeline.

Technologies Used

- Python 3.12
- Docker
- Docker Hub
- Git & GitHub
- GitHub Actions
- YAML

Project Structure

sampleproject/
├── .github/
│   └── workflows/
│       └── docker-build-push.yml
├── src/
│   └── sample/
├── tests/
├── Dockerfile
├── .dockerignore
├── pyproject.toml
└── README.md

Running Locally

1. Clone the repository

git clone YOUR_REPOSITORY_URL
cd sampleproject

2. Build the Docker image

docker build -t sampleproject .

3. Run the container

docker run --rm sampleproject

Docker Hub Publishing

Docker images are automatically built and pushed to Docker Hub using GitHub Actions.

CI/CD Workflow

The pipeline performs the following operations:

1. Checks out the repository.
2. Sets up Docker Buildx.
3. Authenticates with Docker Hub.
4. Builds the Docker image.
5. Tags the image.
6. Pushes the image to Docker Hub.

Workflow Triggers

- Pushes to the "main" branch.
- Pushes version tags matching "v*".
- Pull requests targeting "main" trigger a build without publishing.

Required GitHub Secrets

Configure the following repository secrets:

Secret| Description
"DOCKERHUB_USERNAME"| Docker Hub username
"DOCKERHUB_TOKEN"| Docker Hub access token

Published Image

Docker Hub repository:

"YOUR_DOCKERHUB_USERNAME/sampleproject"

Available tags:

- "latest"
- Git commit SHA

Pulling and Running the Published Image

docker pull YOUR_DOCKERHUB_USERNAME/sampleproject:latest

Run:

docker run --rm YOUR_DOCKERHUB_USERNAME/sampleproject:latest

Learning Objectives

- Understanding Docker image creation.
- Writing and using Dockerfiles.
- Automating builds using GitHub Actions.
- Managing CI/CD workflows using YAML.
- Publishing container images to Docker Hub.
- Working with GitHub repository secrets.

License

Refer to the original project's license and terms.
