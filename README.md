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
                  AWS EC2 INSTANCE
                   Ubuntu Linux
                         |
                  Docker Engine
                         |
                Docker Compose
                         |
              Custom Bridge Network
                    mern-app
                         |
          +--------------+--------------+
          |              |              |
          ▼              ▼              ▼
    +-----------+  +-----------+  +-----------+
    | FRONTEND  |  |  BACKEND  |  |  DATABASE |
    |           |  |           |  |           |
    |  React.js |  | Node.js   |  | MongoDB   |
    |           |  | Express   |  |           |
    | Port 3000 |  | Port 5000 |  | Port 27017|
    +-----------+  +-----------+  +-----------+
                         |
                         |
                  Docker Volume
                    mongodb
                         |
                  Persistent Data
```

### 🔄 Application Workflow

1. The user accesses the React frontend through the browser.
2. The frontend sends HTTP requests to the backend API.
3. The Express backend processes incoming requests.
4. The backend communicates with MongoDB using the internal Docker service name `mongo`.
5. MongoDB stores and retrieves application data.
6. The backend returns the response to the frontend.
7. The frontend displays the results to the user.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | AWS |
| Compute Service | Amazon EC2 |
| Operating System | Ubuntu Linux |
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| Containerization | Docker |
| Container Orchestration | Docker Compose |
| Networking | Docker Bridge Network |
| Storage | Docker Named Volumes |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

```text
mern-docker-aws-deployment/
│
├── client/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── Dockerfile
│
├── server/
│   ├── controllers/
│   ├── db/
│   ├── models/
│   ├── routes/
│   ├── package.json
│   └── Dockerfile
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

## 🐳 Docker Implementation

### 1. Frontend Dockerfile

The frontend Dockerfile creates a Docker image for the React application.

```dockerfile
FROM node:14-slim

WORKDIR /app

COPY package.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

**Key concepts:**
- `FROM` – Defines the base image.
- `WORKDIR` – Sets the working directory inside the container.
- `COPY` – Copies application files.
- `RUN` – Installs application dependencies.
- `EXPOSE` – Documents the application port.
- `CMD` – Starts the React application.

### 2. Backend Dockerfile

The backend Dockerfile creates a separate image for the Node.js and Express application.

```dockerfile
FROM node:14-slim

WORKDIR /backend

COPY package.json ./

RUN npm install

COPY . .

EXPOSE 5000

CMD ["node", "index.js"]
```

The backend connects to MongoDB using the Docker Compose service name:

```javascript
mongodb://mongo:27017/cinema
```

Docker's internal DNS allows containers on the same Compose network to communicate using service names.

---

## ⚙️ Docker Compose Configuration

Docker Compose is used to define and manage all three application services.

```yaml
services:
  frontend:
    build: ./client
    stdin_open: true
    ports:
      - "3000:3000"
    depends_on:
      - backend
    networks:
      - mern-app

  backend:
    build: ./server
    ports:
      - "5000:5000"
    networks:
      - mern-app
    depends_on:
      - mongo

  mongo:
    image: mongo:6
    volumes:
      - mongodb:/data/db
    networks:
      - mern-app

volumes:
  mongodb:

networks:
  mern-app:
    driver: bridge
```

### Important Configurations

| Configuration | Purpose |
|---|---|
| `build` | Builds images using custom Dockerfiles. |
| `ports` | Maps host ports to container ports. |
| `depends_on` | Defines service startup order. |
| `networks` | Connects containers through a custom bridge network. |
| `volumes` | Provides persistent MongoDB storage. |
| `image` | Uses the official MongoDB image. |

**Why a custom bridge network?**

The custom `mern-app` bridge network allows the frontend, backend and database containers to communicate with one another using Docker service names.

**Why Docker volumes?**

The named volume `mongodb` stores database files outside the container's writable layer. This helps preserve database data when containers are recreated.

**Why is MongoDB not publicly exposed?**

MongoDB is accessible internally through the Docker network. Its port is not published to the EC2 host, reducing unnecessary external exposure.

---

## ☁️ AWS EC2 Deployment

The application was deployed on an AWS EC2 Ubuntu instance.

### Deployment Environment

| Component | Configuration |
|---|---|
| Cloud Provider | AWS |
| Service | Amazon EC2 |
| Instance Type | t3.small |
| Operating System | Ubuntu |
| Storage | 20 GB gp3 |
| Container Engine | Docker |
| Orchestration | Docker Compose |

### Deployment Steps

**Step 1: Connect to EC2**

```bash
ssh -i "your-key.pem" ubuntu@YOUR_EC2_PUBLIC_IP
```

**Step 2: Update the system**

```bash
sudo apt update
sudo apt upgrade -y
```

**Step 3: Install Docker and Docker Compose**

```bash
sudo apt install docker.io docker-compose-v2 -y
```

**Step 4: Configure Docker permissions**

```bash
sudo usermod -aG docker ubuntu
newgrp docker
```

**Step 5: Clone the project**

```bash
git clone https://github.com/aiswaryaps123/mern-docker-aws-deployment.git
```

**Step 6: Navigate to the project**

```bash
cd mern-docker-aws-deployment
```

**Step 7: Build Docker images**

```bash
docker compose build
```

**Step 8: Start all services**

```bash
docker compose up -d
```

**Step 9: Verify running containers**

```bash
docker compose ps
```

**Step 10: Check application logs**

```bash
docker compose logs
```

---

## 🌐 Application Access

The application services are exposed through the following ports:

| Service | Port | Access |
|---|---:|---|
| React Frontend | 3000 | `http://YOUR_EC2_PUBLIC_IP:3000` |
| Express Backend | 5000 | `http://YOUR_EC2_PUBLIC_IP:5000` |
| MongoDB | 27017 | Internal Docker network only |

The frontend communicates with the backend API using the configured EC2 public IP.

**AWS Security Group Configuration:**

- SSH – TCP 22 (restricted to administrator's IP)
- Frontend – TCP 3000
- Backend – TCP 5000

For production deployments, application access should be secured using HTTPS, a reverse proxy and appropriate network restrictions.

---

## 🧪 Testing & Verification

The deployment was verified through practical testing.

| Test | Expected Result | Status |
|---|---|---|
| Docker image creation | Frontend and backend images built successfully | ✅ Passed |
| Docker Compose deployment | Three services started successfully | ✅ Passed |
| Container verification | Frontend, backend and MongoDB running | ✅ Passed |
| Backend connectivity | API server responded successfully | ✅ Passed |
| Database connectivity | Backend connected to MongoDB | ✅ Passed |
| Frontend accessibility | React application loaded in browser | ✅ Passed |
| Movie insertion | Application successfully inserted movie data | ✅ Passed |
| Movie retrieval | Application displayed saved movie data | ✅ Passed |
| Persistent storage | MongoDB configured with a named volume | ✅ Configured |

---

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Writing Dockerfiles for frontend and backend applications.
- Building and managing custom Docker images.
- Running multiple containers using Docker Compose.
- Understanding Docker bridge networking and service discovery.
- Configuring persistent storage using Docker named volumes.
- Connecting a Node.js backend to MongoDB within a containerized environment.
- Deploying Docker applications on AWS EC2.
- Configuring AWS Security Groups for application connectivity.
- Troubleshooting API connectivity and frontend deployment issues.
- Managing application source code using Git and GitHub.

---

## 🚀 Future Enhancements

Some improvements planned for future iterations:

- Implement a production-ready frontend build using Nginx.
- Upgrade Node.js and application dependencies to supported versions.
- Configure HTTPS using an SSL/TLS certificate.
- Use environment variables for application configuration.
- Introduce a reverse proxy for frontend and backend routing.
- Implement CI/CD automation using Jenkins or GitHub Actions.
- Explore deployment using Amazon ECS or Kubernetes.
- Integrate application monitoring and centralized logging.

---

## 👩‍💻 About This Project

This project was completed as a hands-on Cloud & DevOps learning project to gain practical experience in Docker containerization, multi-container application deployment and AWS infrastructure.

**Project Author:** Aiswarya PS

**GitHub:** [@aiswaryaps123](https://github.com/aiswaryaps123)

**Repository:** [mern-docker-aws-deployment](https://github.com/aiswaryaps123/mern-docker-aws-deployment)

### Source Code Acknowledgement

The original MERN application structure was sourced from [AmalkumarG/mern_docker](https://github.com/AmalkumarG/mern_docker).

The Dockerfiles, Docker Compose configuration, container networking and storage setup, AWS EC2 deployment and deployment troubleshooting were implemented as part of this project.

---

<p align="center">
  <b>Learning by Building. Growing Through Cloud & DevOps. 🚀</b>
  <br>
  <i>One project at a time, one step closer to becoming a Cloud & DevOps Engineer.</i>
</p>
