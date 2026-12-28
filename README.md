# Company Website

## Application
A responsive company landing page built using HTML and CSS.

## Project Structure

- index.html
- style.css
- Dockerfile
- Jenkinsfile
- README.md

## Docker

Docker uses the official Nginx Alpine image
to serve the website.

## Jenkins CI/CD

Jenkins fetches the source code from GitHub,
builds a Docker image on the build server,
pushes it to Docker Hub, and deploys it
on the deployment server.

## Deployment

The website runs on port 9090.
