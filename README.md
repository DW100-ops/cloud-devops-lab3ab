Cloud DevOps Lab 3A & 3B: Docker Containerization & Continuous Deployment

This repository contains a static HTML website packaged into a Docker container using Nginx, paired with an automated CI/CD pipeline built with GitHub Actions and deployed to GitHub Pages.

Project Structure

Show Code
Download diagram SVG

Lab 3A: Local Docker Build & Run

1. Build the Docker image:bash
docker build -t my-site .
Use code with caution.
2. Run the container on port 8080:bash
docker run -d -p 8080:80 --name my-site-test my-site
Use code with caution.
3. Verify the running container:bash
docker ps
docker logs my-site-test
Use code with caution.
Open http://localhost:8080 (or the forwarded port in GitHub Codespaces) in your browser to view the application.
4. Clean up:bash
docker stop my-site-test
docker rm my-site-test
docker rmi my-site
Use code with caution.

Lab 3B: Automated CI/CD Pipeline

Every push to the main branch automatically triggers the Build and Deploy GitHub Actions workflow (.github/workflows/deploy.yml):
1. build-image Job:
	• Checks out the repository code.
	• Builds a Docker image tagged with the commit SHA (my-site:${{ github.sha }}).
	• Starts a temporary container and runs a smoke test (curl --fail http://localhost:8080) to verify the site responds properly.
2. deploy Job:
	• Waits for build-image to succeed (needs: build-image).
	• Uploads the ./site directory as a GitHub Pages artifact and deploys the live website.

Live Demo

View the deployed site on GitHub Pages:
https://YOUR_USERNAME.github.io/cloud-devops-lab3a/
