# Containerized Web App & CI/CD Pipeline

This project packages an HTML page in Nginx using Docker and automates builds, smoke tests, and GitHub Pages deployments via GitHub Actions.

## Quick Start

1. Build: `docker build -t my-site .`
2. Run: `docker run -d -p 8080:80 --name my-site-test my-site`
3. Stop & remove: `docker rm -f my-site-test && docker rmi my-site`

## Live Site

https://github.io
