# Containerized Web App & CI/CD Pipeline

![Build and Deploy](https://github.com)

This project packages an HTML page in Nginx using Docker and automates builds, smoke tests, and GitHub Pages deployments via GitHub Actions.

## How this pipeline works

```mermaid
flowchart LR
  A[Commit to main] --> B[Build Docker image]
  B --> C[Smoke test container]
  C --> D{Manual approval}
  D --> E[Deploy to GitHub Pages]
  E --> F[Live website]
```

When a developer commits code to the `main` branch, the GitHub Actions workflow checks out the repository, builds a Docker image from the `Dockerfile`, and runs a smoke test to verify that the containerized website starts properly. Before releasing to production, the pipeline pauses at a manual approval gate on the `github-pages` environment so an authorized reviewer can inspect and approve the deployment. Once approved, the deploy job publishes the updated static site to GitHub Pages. In a cloud production environment, this CI/CD workflow could run on AWS CodePipeline and CodeBuild, Azure Pipelines, or Google Cloud Build and Cloud Deploy, while container images could be stored in Amazon ECR, Azure Container Registry, or Google Artifact Registry.

## Quick Start

1. Build: `docker build -t my-site .`
2. Run: `docker run -d -p 8080:80 --name my-site-test my-site`
3. Stop & remove: `docker rm -f my-site-test && docker rmi my-site`

## Live Site

https://github.io
