# ZenPharma Frontend

**React 18 | Nginx | Docker | Kubernetes | AWS EKS | Argo CD**

![ZenPharma Frontend Architecture](./images/frontend_architecture.png)

## Project Overview

ZenPharma is a cloud-native pharmaceutical platform featuring a modern React frontend and an AWS-based DevOps deployment architecture.

This repository contains the frontend application and its CI/CD pipeline. It demonstrates how to build, test, containerize, scan, and deploy a web application using modern DevOps and Platform Engineering practices.

## Key Features

- Modern user interface built with React 18
- Nginx for production web serving
- Multi-stage Docker containerization
- Kubernetes deployment on Amazon EKS
- GitOps-based continuous deployment with Argo CD
- Automated CI/CD with GitHub Actions
- Container image management using Amazon ECR
- Code quality and security checks

## Technology Stack

| Category               | Technology         |
| ---------------------- | ------------------ |
| Frontend Framework     | React 18           |
| Package Manager        | npm                |
| Web Server             | Nginx              |
| Containerization       | Docker             |
| Orchestration          | Kubernetes         |
| Cloud Platform         | AWS                |
| Kubernetes Service     | Amazon EKS         |
| Container Registry     | Amazon ECR         |
| CI/CD                  | GitHub Actions     |
| GitOps                 | Argo CD            |
| Infrastructure as Code | Terraform          |
| Code Quality           | ESLint, SonarCloud |
| Security Scanning      | Trivy              |

## Architecture

The frontend follows this deployment workflow:

**React → GitHub Actions → Docker → Amazon ECR → GitOps → Argo CD → AWS EKS → Application Load Balancer**

1. Developers push application changes to GitHub.
2. GitHub Actions runs the configured CI/CD pipeline.
3. The application is built and packaged into a Docker image.
4. The image is scanned and pushed to Amazon ECR.
5. The GitOps repository is updated with the new image tag.
6. Argo CD detects the GitOps changes and synchronizes the Kubernetes deployment.
7. The application is exposed through an AWS Application Load Balancer.

## Repository Structure

```text
frontend/
├── .github/
│   └── workflows/
│       └── ci-pharma-ui.yml
├── public/
├── src/
├── Dockerfile
├── nginx.conf
├── package.json
└── package-lock.json
```

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/MuseDevOps-Labs/frontend.git
cd frontend
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the development server

```bash
npm start
```

Open your browser:

```text
http://localhost:3000
```

### 4. Run tests

```bash
npm test
```

## Docker

### Build the Docker image

```bash
docker build -t zenpharma-frontend .
```

### Run the container

```bash
docker run -d \
  --name zenpharma-frontend \
  -p 8080:80 \
  zenpharma-frontend
```

Open:

```text
http://localhost:8080
```

## CI/CD Pipeline

The GitHub Actions workflow is located at:

```text
.github/workflows/ci-pharma-ui.yml
```

The pipeline automates the configured build, validation, security, and deployment stages:

1. Source code checkout.
2. Dependency installation and application validation.
3. Code quality and security checks.
4. Docker image build.
5. Container image scanning.
6. Authentication to AWS using GitHub Actions OIDC.
7. Image push to Amazon ECR.
8. GitOps repository update with the new image tag.
9. Argo CD synchronization to AWS EKS.

### AWS Container Registry

The frontend Docker image is stored in Amazon ECR.

```text
426197263065.dkr.ecr.eu-north-1.amazonaws.com/pharma-ui
```

AWS authentication uses OIDC federation rather than long-lived AWS access keys.

## Kubernetes Deployment

The frontend runs on Amazon EKS.

| Configuration        | Value              |
| -------------------- | ------------------ |
| AWS Region           | eu-north-1         |
| EKS Cluster          | pharma-dev-cluster |
| Kubernetes Namespace | dev                |
| Deployment           | pharma-ui          |
| Service              | pharma-ui          |
| Argo CD Application  | pharma-ui-dev      |
| Container Registry   | Amazon ECR         |

### Verify the deployment

```bash
kubectl get pods -n dev
kubectl get deployments -n dev
kubectl get services -n dev
kubectl get ingress -n dev
```

### Check Argo CD synchronization

```bash
kubectl get applications -n argocd
```

The expected application health is:

```text
Sync Status: Synced
Health Status: Healthy
```

## GitOps Integration

The frontend deployment configuration is maintained in the separate GitOps repository:

[ MuseDevOps-Labs/gitops ](https://github.com/MuseDevOps-Labs/gitops)

The deployment uses:

- Argo CD for continuous delivery.
- Helm for Kubernetes application configuration.
- Environment-specific values for development.
- Git as the source of truth for deployment configuration.

## ZenPharma Ecosystem

ZenPharma is organized into separate repositories:

| Repository                                              | Responsibility                                  |
| ------------------------------------------------------- | ----------------------------------------------- |
| [frontend](https://github.com/MuseDevOps-Labs/frontend) | React frontend application                      |
| [gitops](https://github.com/MuseDevOps-Labs/gitops)     | Kubernetes and Argo CD deployment configuration |
| Infrastructure repository                               | Terraform and AWS infrastructure                |

## Current Deployment Status

The frontend has been deployed successfully to AWS EKS.

- Kubernetes deployment: Running
- Argo CD application: Synced and Healthy
- Kubernetes service: Available
- AWS Application Load Balancer: Provisioned

**Note:** The frontend deployment is separate from backend deployment. Features that require API communication depend on the corresponding backend services being available.

## Security Practices

- AWS authentication through GitHub OIDC.
- No long-lived AWS access keys in GitHub Actions.
- Container image scanning.
- Kubernetes secrets managed through AWS Secrets Manager and External Secrets Operator.
- Private database networking.
- GitOps-based deployment management.

## Project Goal

Demonstrate practical AWS DevOps and Platform Engineering skills through a cloud-native pharmaceutical application using:

- Infrastructure as Code
- Docker and Kubernetes
- AWS cloud services
- CI/CD automation
- GitOps
- Container security
- Cloud-native deployment practices

---

**Building a healthier tomorrow with ZenPharma.**
