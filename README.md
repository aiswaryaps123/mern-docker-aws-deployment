# 🚀 Containerized MERN Stack Application Deployment on AWS EC2

### Building, Containerizing & Deploying a Full-Stack Application Using Docker, Docker Compose & AWS

<p align="center">
  <img src="https://img.shields.io/badge/AWS-EC2-orange?logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker_Compose-Orchestration-2496ED?logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?logo=mongodb&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-Ubuntu-E95420?logo=ubuntu&logoColor=white" />
</p>

---

## 📌 Project Overview

This project demonstrates the containerization and deployment of a **MERN (MongoDB, Express.js, React.js, Node.js) full-stack web application** on an AWS EC2 Ubuntu instance using Docker and Docker Compose.

The application consists of three independent services:

- **Frontend:** React.js application
- **Backend:** Node.js and Express.js REST API
- **Database:** MongoDB

Each component runs inside its own Docker container. Docker Compose manages the multi-container application, while a custom Docker bridge network enables communication between services.

A Docker named volume ensures MongoDB data persists beyond the lifecycle of individual containers.

The application was deployed on AWS EC2 and tested successfully, including end-to-end movie insertion and retrieval.

## 🎯 Project Objectives

- Understand practical Docker containerization.
- Create custom Docker images using Dockerfiles.
- Deploy a multi-container application using Docker Compose.
- Configure inter-container communication using Docker networking.
- Implement persistent database storage using Docker volumes.
- Deploy a containerized application on AWS EC2.
- Troubleshoot frontend-to-backend API connectivity.

---

## 🏗️ Architecture

The application follows a three-tier architecture.

```text
                  USER / WEB BROWSER
                         |
                         |
                 
