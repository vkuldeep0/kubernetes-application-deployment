# Kubernetes Application Deployment with Helm

## Project Overview
This project demonstrates a **containerized Flask application** deployed on **Kubernetes**, with **Helm templates** to simplify deployment and configuration management.  
The project highlights the use of **Docker for packaging**, **Kubernetes for orchestration**, and **Helm for reusable templates**.

---

## Problem Statement
Manually deploying applications using Kubernetes YAML files can lead to:
- Configuration duplication
- Difficult environment-specific deployments
- Hard-to-maintain infrastructure  

This project addresses these issues by:
1. Containerizing the application with Docker.
2. Deploying it on Kubernetes for scalability.
3. Using Helm to make deployments **reusable and parameterized**.

---

## Architecture
+-----------+ +-------------------+ +------------------+
| User | -----> | Kubernetes Ingress| -----> | Flask Pods |
+-----------+ +-------------------+ +------------------+
|
v
+----------------+
| Service |
| (NodePort) |
+----------------+



**Workflow**:
1. User sends HTTP request.
2. Ingress (if configured) routes traffic to Service.
3. Service load-balances the request across Flask pods managed by Deployment.
4. Pods run Dockerized Flask app with all dependencies isolated.

---

## Technologies Used
- **Docker**: Containerization
- **Kubernetes**: Orchestration (Deployment, Service)
- **Helm**: Template and manage Kubernetes manifests
- **Python & Flask**: Application
- **Minikube**: Local Kubernetes cluster

---

## Project Structure
kubernetes-application-deployment/
├── app.py # Flask application
├── Dockerfile # Docker image definition
├── requirements.txt # Python dependencies
├── k8s/ # Optional reference folder with static YAMLs
│ ├── deployment.yaml
│ └── service.yaml
└── flask-app/ # Helm chart folder
├── Chart.yaml
├── values.yaml
└── templates/
├── deployment.yaml
└── service.yaml



---

## Setup & Deployment

### 1. Clone repository
```bash
git clone <your-repo-url>
cd kubernetes-application-deployment
```
