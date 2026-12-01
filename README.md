# 3-Tier Chat Application – Docker & Kubernetes

A containerized 3-tier chat application built using React, Node.js, and MongoDB. The application is deployed using Docker and Kubernetes, demonstrating containerization, orchestration, service discovery, ingress configuration, and persistent storage.

## 🚀 Project Overview

This project implements a three-tier architecture:

1. **Frontend:** React – User interface for the chat application.
2. **Backend:** Node.js – Handles application logic and API requests.
3. **Database:** MongoDB – Stores application and chat data.

The application uses Docker for containerization and Kubernetes for deployment and management.

## 🏗️ Architecture

```text
             Users
               |
               v
          NGINX Ingress
               |
               v
       Frontend Service
               |
               v
        React Frontend
               |
               v
       Backend Service
               |
               v
        Node.js Backend
               |
               v
       MongoDB Service
               |
               v
          MongoDB DB
               |
               v
        Persistent Volume
```

## 🛠️ Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Node.js |
| Database | MongoDB |
| Containerization | Docker |
| Container Orchestration | Kubernetes |
| Networking | Kubernetes Services, NGINX Ingress |
| Storage | Persistent Volumes (PV), Persistent Volume Claims (PVC) |
| Version Control | Git, GitHub |

## 📂 Project Structure

```text
3-tier-chat-application/
│
├── README.md
│
└── full-stack_chatApp/
    ├── frontend/
    ├── backend/
    ├── nginx.conf
    ├── docker-compose.yml
    │
    └── k8s/
        ├── namespace.yml
        ├── backend-depolyment.yml
        ├── backend-service.yml
        ├── frontend-depolyment.yml
        ├── frontend-service.yml
        ├── mongodb-depolyment.yml
        ├── mongodb-service.yml
        ├── mongodb-pv.yml
        ├── mongodb-pvc.yml
        └── ingress.yml
```

## ⚙️ Prerequisites

Install the following tools before deployment:

- Docker
- Docker Compose
- Kubernetes cluster (Minikube or Kind)
- kubectl
- Git

## 🐳 Docker Deployment

Clone the repository:

```bash
git clone https://github.com/Dineshelimisetti/3-tier-chat-application.git

cd 3-tier-chat-application/full-stack_chatApp
```

Build and start the containers:

```bash
docker compose up -d --build
```

Check running containers:

```bash
docker ps
```

Stop the application:

```bash
docker compose down
```

## ☸️ Kubernetes Deployment

Navigate to the project directory:

```bash
cd full-stack_chatApp
```

### 1. Create Namespace

```bash
kubectl apply -f k8s/namespace.yml
```

### 2. Deploy MongoDB and Persistent Storage

```bash
kubectl apply -f k8s/mongodb-pv.yml
kubectl apply -f k8s/mongodb-pvc.yml
kubectl apply -f k8s/mongodb-depolyment.yml
kubectl apply -f k8s/mongodb-service.yml
```

### 3. Deploy Backend

```bash
kubectl apply -f k8s/backend-service.yml
kubectl apply -f k8s/backend-depolyment.yml
```

### 4. Deploy Frontend

```bash
kubectl apply -f k8s/frontend-service.yml
kubectl apply -f k8s/frontend-depolyment.yml
```

### 5. Configure Ingress

```bash
kubectl apply -f k8s/ingress.yml
```

Configure the required Kubernetes secrets and application environment variables before starting the workloads. Do not commit real credentials to GitHub.

## 🔍 Verify Kubernetes Resources

Check pods:

```bash
kubectl get pods -n chat-app
```

Check services:

```bash
kubectl get svc -n chat-app
```

Check deployments:

```bash
kubectl get deployments -n chat-app
```

Check ingress:

```bash
kubectl get ingress -n chat-app
```

Check persistent storage:

```bash
kubectl get pv
kubectl get pvc -n chat-app
```

## 📈 Scaling

Scale the backend deployment:

```bash
kubectl scale deployment backend-deployment --replicas=3 -n chat-app
```

Check the deployment:

```bash
kubectl get pods -n chat-app
```

## 🛠️ Troubleshooting & Issues Resolved

### 1. CrashLoopBackOff

**Problem:** Backend pods entered the CrashLoopBackOff state.

**Root Cause:** Incorrect MongoDB connection URI and JWT secret environment variable configuration.

**Solution:**
- Corrected the MongoDB connection URI.
- Fixed the JWT secret configuration.
- Restarted the backend deployment.

**Result:** Backend pods started successfully.

### 2. MongoDB Persistent Storage

**Problem:** Database data needed to persist beyond container restarts.

**Solution:**
- Configured Persistent Volume (PV).
- Created Persistent Volume Claim (PVC).
- Connected MongoDB to persistent storage.

### 3. Application Scaling

**Implementation:** Scaled application replicas from 3 to 10 to practice Kubernetes workload scaling.

## 🎯 Key Learnings

- Implementing 3-tier application architecture.
- Creating and managing Docker containers.
- Deploying applications using Kubernetes.
- Configuring Kubernetes Deployments and Services.
- Setting up NGINX Ingress.
- Managing MongoDB persistent storage.
- Troubleshooting CrashLoopBackOff errors.
- Scaling Kubernetes workloads.
- Managing application environment variables and secrets.

## 👨‍💻 Author

**Dinesh Elimisetti**

- GitHub: https://github.com/Dineshelimisetti
- Project Repository: https://github.com/Dineshelimisetti/3-tier-chat-application


