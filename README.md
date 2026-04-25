# Docker Lab: Containerizing a Three-Tier Application
**INET 4031 - Introductions to Systems**

This lab introduces Docker and Docker Compose by having you containerize a
real, multi-service application. You will package three components: Apache,
Flask, and MariaDB. These will be packaged into separate containers and wired together so they function as a complete application.

The application code and scaffolding are provided. Your job is to complete the Dockerfiles, verify the stack runs correctly, and document your work below.

> **Directions and explanations for this lab are on the repository Wiki.**
> Refer to the Wiki pages for step-by-step instructions.

---

*The sections below are for you to fill out. Replace each placeholder with your own content before submitting. Having a detailed README is the best practice for showing your work in future GitHub repositories.*

---

# Project Overview

This application is a support ticketing system. Users can view and create tickets through the website interface.
The three parts of the system include: An apache web server, a Flask application, and a MariaDB database.
Users interact with the system through a web browser.

# Prerequisites

The following need to be installed and configured on the VM:
- Docker
- Docker Compose
- Linux Environment
- Git

The user must have permission to run docker commands without sudo by using the following commands:
sudo usermod -aG docker $USER
newgrp docker

# Getting Started

To run this project from a fresh clone follow these steps:
1. Clone the repository
2. cd into the repository
3. Start the docker containers
- docker compose up --build -d
4. Ensure the containers are running
- docker compose ps

# Configuration

The .env file is used to store variables used by docker compose.
The variables contained in the .env file include:
- DB_HOST
- DB_NAME
- DB_USER
- DB_PASSWORD
- DB_ROOT_PASSWORD

# Verification

The check script is used to confirm the stack is running correctly. 
First enter the command: chmod +x check-lab.sh
Then run the check script: ./check-lab.sh
If everything is working correctly, the output from the script should say, "Results: 9 passed, 0 failed"

# Feedback (Optional)

<!-- Do you have any feedback you would like to give us after completing this lab? What are some things you enjoyed? What about others that you felt was lackluster? Or maybe there was something that we missed that you'd love for us to touch on! This will help us improve the INET 4031 lab experience. We appreciate everything we can get!  -->

# Lab 13 - Kubernetes Deployment

In this lab the app we created in lab 12 from docker compose was migrated to Kubernetes.

Kubernetes manages operations such as container orchestration, service discovery, and self healing. If a pod is deleted, kubernetes will automatically recreate it based on how it's defined in the deployment.

# Kubernetes Deployment Commands

kubectl apply -f k8s/

# Accessing the Kubernetes Application

http://192.168.56.102:30080