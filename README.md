# ZenPharma – Frontend

![ZenPharma Frontend Architecture](./images/frontend_architecture.png)

**React | Docker | Nginx | AWS EKS | Kubernetes | ArgoCD | CI/CD**

The ZenPharma frontend is a React 18 web application built for a cloud-native pharmaceutical management platform. It is containerized using Docker, served through Nginx, and deployed to Amazon EKS using GitOps practices with ArgoCD.

## Project Overview

This repository contains the frontend application for the ZenPharma platform.

The application demonstrates modern frontend delivery and DevOps practices, including:

- React 18 application development
- Docker multi-stage builds
- Nginx web server configuration
- Kubernetes deployment
- AWS Elastic Kubernetes Service (EKS)
- GitOps deployment using ArgoCD
- CI/CD automation using GitHub Actions
- Container image management using Amazon ECR

## Architecture

The frontend deployment workflow:

1. Developers push code to GitHub.
2. GitHub Actions runs the CI/CD pipeline.
3. Docker builds the frontend container image.
4. The image is pushed to Amazon ECR.
5. Kubernetes manifests are updated in the GitOps repository.
6. ArgoCD synchronizes the application with Amazon EKS.
7. Nginx serves the React application.

## Technology Stack

| Technology     | Purpose                 |
| -------------- | ----------------------- |
| React 18       | Frontend application    |
| Node.js 22     | Build environment       |
| Docker         | Containerization        |
| Nginx          | Web server              |
| Kubernetes     | Container orchestration |
| AWS EKS        | Managed Kubernetes      |
| Amazon ECR     | Container registry      |
| ArgoCD         | GitOps deployment       |
| GitHub Actions | CI/CD automation        |

## Docker

Build the Docker image:

```bash
docker build -t pharma-ui .
```

Run the container:

```bash
docker run -d -p 8080:80 --name pharma-ui pharma-ui
```

Access the application:

```text
http://localhost:8080
```

## Repository Structure

```text
frontend/
├── public/
├── src/
├── docs/
│   └── images/
│       └── zenpharma-readme.png
├── Dockerfile
├── nginx.conf
├── package.json
├── package-lock.json
└── README.md
```

## Related Repositories

- [ZenPharma Infrastructure](https://github.com/MuseDevOps-Labs/infra) – AWS infrastructure provisioned using Terraform.

## Author

**MuseDevOps-Labs**

Cloud & DevOps Engineering | AWS | Terraform | Kubernetes | CI/CD
