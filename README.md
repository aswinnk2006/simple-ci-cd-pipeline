# Simple CI/CD Pipeline

A simple web application demonstrating automated deployment using DevOps tools.

## Technologies

- HTML
- CSS
- JavaScript
- Git & GitHub
- Jenkins
- GitHub Webhooks
- Docker
- AWS EC2

## CI/CD Workflow

1. Develop application using VS Code.
2. Push source code to GitHub.
3. GitHub Webhook triggers Jenkins.
4. Jenkins pulls the latest code.
5. Jenkins builds a Docker image.
6. Jenkins deploys the Docker container.
7. Application runs on AWS EC2.

## Docker Commands

Build image:

docker build -t simple-cicd-pipeline .

Run container:

docker run -d -p 8085:80 --name simple-cicd-app simple-cicd-pipeline

## Project Goal

To understand automated CI/CD deployment using Jenkins, GitHub, Docker and AWS EC2.