# Automated Docker Image Deployment to Amazon ECR using Jenkins CI/CD

## 📌 Project Overview

This project demonstrates a complete CI/CD pipeline that automatically builds a Docker image from a Node.js application and pushes it to Amazon ECR using Jenkins.

The goal of this project is to understand containerization, continuous integration, and continuous deployment using DevOps tools.

---

## 🧰 Technologies Used

* Docker
* Jenkins
* AWS EC2
* AWS ECR
* GitHub
* Node.js
* Linux

---

## 🏗️ Project Architecture

Developer pushes code to GitHub → Jenkins pipeline triggers → Docker image builds → Image pushed to Amazon ECR → Application runs in container

---

## 📁 Project Structure

docker-ecr-jenkins-project

Dockerfile
server.js
package.json
Jenkinsfile
README.md

---

## ⚙️ Setup Steps

### 1️⃣ Clone Repository

git clone https://github.com/Sanket-BL/docker-ecr-jenkins-project.git

cd docker-ecr-jenkins-project

---

### 2️⃣ Build Docker Image

docker build -t node-app .

---

### 3️⃣ Run Docker Container

docker run -p 3000:3000 node-app

---

### 4️⃣ Tag Docker Image for ECR

docker tag node-app:latest 976046823821.dkr.ecr.us-east-2.amazonaws.com/node-app:latest

---

### 5️⃣ Login to Amazon ECR

aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin 976046823821.dkr.ecr.us-east-2.amazonaws.com

---

### 6️⃣ Push Image to ECR

docker push 976046823821.dkr.ecr.us-east-2.amazonaws.com/node-app:latest

---

## 🔄 Jenkins CI/CD Pipeline

The Jenkins pipeline performs the following tasks:

1. Pulls the latest code from GitHub
2. Builds the Docker image
3. Tags the Docker image
4. Logs into Amazon ECR
5. Pushes the image to ECR

---

## 🖥️ Application Output

Access the application in the browser:

http://EC2-PUBLIC-IP:3000

Output:

Hello from Docker Node App!

---

## 📸 Screenshots

Add screenshots of the following:

* Running application in browser
* Docker container running
* Docker images list
* Jenkins pipeline build
* Amazon ECR repository
* GitHub repository

---

## 🎯 Learning Outcomes

Through this project I learned:

* Containerization using Docker
* CI/CD pipeline creation with Jenkins
* Container registry management using Amazon ECR
* Integration of GitHub with Jenkins
* Deploying containerized applications on AWS EC2

---

## 👨‍💻 Author

Sanket Survase
Cloud & DevOps Enthusiast
