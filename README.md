# ZenPharma – React Frontend Application

**React | Docker | Nginx | AWS EKS | GitHub Actions | ArgoCD**

A cloud-native frontend application demonstrating how to build, containerize, secure, and deploy a modern web application using React and modern DevOps and Platform Engineering practices.

## Project Overview

ZenPharma is a DevOps portfolio project focused on building and deploying a modern pharmaceutical application frontend.

The application is developed using React 18 and served through Nginx inside a Docker container.

The project follows modern CI/CD and GitOps principles to automate application testing, security scanning, container image builds, and deployment to Amazon EKS.

## Architecture

The frontend deployment integrates the following technologies and AWS services:

- **React 18** – Frontend application development.
- **Docker** – Application containerization.
- **Nginx** – Production web server.
- **Amazon ECR** – Container image registry.
- **Amazon EKS** – Managed Kubernetes infrastructure.
- **GitHub Actions** – CI/CD automation.
- **ArgoCD** – GitOps-based application deployment.
- **AWS IAM** – Identity and access management.
- **GitHub OIDC** – Secure authentication between GitHub Actions and AWS.
- **Trivy** – Container vulnerability scanning.
- **Cosign** – Container image signing.

## Technology Stack

| Technology     | Purpose                           |
| -------------- | --------------------------------- |
| React 18       | Frontend development              |
| JavaScript     | Application programming           |
| npm            | Package management                |
| Docker         | Containerization                  |
| Nginx          | Web server                        |
| AWS ECR        | Container image registry          |
| Amazon EKS     | Kubernetes orchestration          |
| Kubernetes     | Container orchestration           |
| GitHub Actions | CI/CD automation                  |
| GitHub OIDC    | AWS authentication                |
| ArgoCD         | GitOps deployment                 |
| Terraform      | Infrastructure as Code            |
| CodeQL         | Static security analysis          |
| Semgrep        | Security scanning                 |
| npm audit      | Dependency vulnerability scanning |
| Trivy          | Container image scanning          |
| Cosign         | Container image signing           |
| Jest           | Application testing               |
| ESLint         | Code quality                      |

## Repository Structure

```text
frontend/
├── .github/
│   └── workflows/
├── public/
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   └── App.jsx
├── Dockerfile
├── nginx.conf
├── .eslintrc.js
├── package.json
├── package-lock.json
└── README.md
```

## Application Development

The application is developed using React 18 and npm.

The frontend is organized into reusable components, pages, and services to support maintainability and integration with backend microservices.

## Containerization

Docker is used to package the frontend application into a production-ready container image.

The Dockerfile follows a multi-stage build approach:

1. Build the React application using Node.js.
2. Generate optimized production files.
3. Copy the production build into an Nginx image.
4. Serve the application through Nginx.

## CI/CD

GitHub Actions is used to automate the frontend CI/CD workflow.

The pipeline includes:

1. Code quality validation using ESLint.
2. Application testing using Jest.
3. Static security analysis using CodeQL.
4. Security scanning using Semgrep.
5. Dependency vulnerability scanning using npm audit.
6. Docker image building.
7. Container vulnerability scanning using Trivy.
8. Container image publishing to Amazon ECR.
9. Container image signing using Cosign.
10. GitOps configuration updates for development deployment.
11. QA promotion through GitHub pull requests.

## Deployment

The frontend is deployed to Amazon EKS using Docker and Kubernetes.

ArgoCD manages application synchronization through a separate GitOps repository.

The deployment workflow supports multiple environments:

- **Development (DEV)** – Initial application deployment and testing.
- **Quality Assurance (QA)** – Application validation before production.
- **Production (PROD)** – Production deployment after promotion approval.

## Security Practices

- GitHub Actions authentication using AWS OIDC.
- AWS IAM least-privilege principles.
- Non-root Docker container execution.
- Dependency vulnerability scanning.
- Static Application Security Testing (SAST).
- Container image vulnerability scanning.
- Container image signing using Cosign.
- Secure environment configuration using Kubernetes ConfigMaps and secrets.

## Related Repositories

- **[infra](https://github.com/MuseDevOps-Labs/infra)** – AWS infrastructure provisioned using Terraform.
- **[backend](https://github.com/MuseDevOps-Labs/backend)** – Backend application and microservices.
- **[gitops](https://github.com/MuseDevOps-Labs/gitops)** – Kubernetes, Helm, and ArgoCD deployment configurations.

## Project Goals

- Develop practical AWS Cloud and DevOps engineering skills.
- Build and containerize modern frontend applications.
- Implement automated CI/CD pipelines.
- Understand Docker and Kubernetes deployment.
- Automate application delivery using GitOps and ArgoCD.
- Apply DevSecOps and container security practices.
- Integrate frontend applications with cloud-native backend services.

## Current Status

This repository is an evolving learning and portfolio project. Frontend development, containerization, CI/CD automation, security scanning, and Kubernetes deployment are developed incrementally.

![ZenPharma Frontend Architecture](images/frontend_architecture.png)
