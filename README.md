# ZenPharma Frontend

\*_React 18 | Nginx | Docker | Kubernetes | AWS EKS | ArgoCD_!

![ZenPharma Frontend Architecture](./images/zenpharma_frontend_architecture.png)

## Project Overview

ZenPharma is a cloud-native pharmaceutical platform with a modern React frontend. It demonstrates how to build, containerize, secure, and deploy a web application using modern DevOps and Platform Engineering practices.

## Key Features

- Modern user interface built with React 18
- Nginx web server
- Multi-stage Docker containerization
- Kubernetes deployment on AWS EKS
- GitOps-ready deployment with ArgoCD
- Code quality and security scanning

## Technology Stack

| Category           | Technology                  |
| ------------------ | --------------------------- |
| Frontend Framework | React 18                    |
| Build Tool         | Create React App / npm      |
| Web Server         | Nginx                       |
| Containerization   | Docker                      |
| Orchestration      | Kubernetes                  |
| Cloud Platform     | AWS EKS                     |
| GitOps             | ArgoCD                      |
| Code Quality       | ESLint, Prettier            |
| Testing            | Jest, React Testing Library |

## Architecture

The frontend application follows this deployment flow:

**React → Nginx → Docker → AWS EKS**

The application is built into a production-ready Docker image, served by Nginx, and deployed to AWS EKS through a GitOps workflow using ArgoCD.

## Repository Structure

```text
frontend/
├── images/
│   └── frontend_architecture.png
├── public/
├── src/
├── Dockerfile
├── nginx.conf
├── package.json
└── package-lock.json
```

## Quick Start

### 1. Install dependencies

```bash
npm install
```

### 2. Start the development server

```bash
npm start
```

Open your browser:

```text
http://localhost:3000
```

### 3. Run tests

```bash
npm test
```

## Docker

Build the Docker image:

```bash
docker build -t zenpharma-frontend .
```

Run the container:

```bash
docker run -p 8080:80 zenpharma-frontend
```

Open:

```text
http://localhost:8080
```

## CI/CD Pipeline

The CI/CD pipeline automates:

1. Linting, testing, and code quality checks.
2. Security scanning with CodeQL, Semgrep, and Trivy.
3. Docker image build and push to Amazon ECR.
4. Deployment to AWS EKS through ArgoCD.
5. Opening a QA pull request.

## ZenPharma Ecosystem

This frontend is part of the wider ZenPharma platform:

- **zen-infra** — Infrastructure as Code.
- **zen-pharma-backend** — Backend services.
- **zen-gitops** — GitOps deployment configuration.

## Project Goal

Demonstrate practical AWS DevOps and Platform Engineering skills through a cloud-native application using Infrastructure as Code, containerization, Kubernetes, CI/CD, and GitOps.

---

**Building a healthier tomorrow with ZenPharma.**
