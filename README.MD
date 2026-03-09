# Automated Docker Image Deployment to Amazon ECR with Jenkins

## Project Overview
This project demonstrates a CI/CD pipeline that automatically builds a Docker image and pushes it to Amazon ECR using Jenkins.

## Architecture
GitHub → Jenkins → Docker → Amazon ECR → AWS Lambda

## Technologies Used
- Docker
- Jenkins
- AWS ECR
- AWS Lambda
- GitHub
- Node.js

## Project Workflow
1. Developer pushes code to GitHub
2. Jenkins pipeline is triggered
3. Jenkins builds the Docker image
4. Docker image is tagged
5. Jenkins pushes the image to Amazon ECR
6. AWS Lambda can be triggered after image push

## Docker Commands Used
Build image
