# Production-Level Three-Tier Blog Application on Amazon EKS

**Live Application:** http://a40129e7a772e4cdc880754c914d2422-956868843.ap-south-1.elb.amazonaws.com

A three-tier blog application deployed on Amazon EKS using containerized React and Node.js services, Amazon RDS MySQL, Jenkins CI/CD, Amazon ECR, Trivy, Prometheus and Grafana.

## Project Overview

- **Frontend:** React, Vite and Nginx
- **Backend:** Node.js and Express REST API
- **Database:** Amazon RDS MySQL
- **Containerization:** Docker
- **Orchestration:** Amazon EKS and Kubernetes
- **CI/CD:** Jenkins
- **Container Registry:** Amazon ECR
- **Security Scanning:** Trivy
- **Monitoring:** Prometheus and Grafana

## Architecture

```mermaid
flowchart TD
    U[Users / Web Browser] --> LB[AWS Load Balancer]
    LB --> FE[React Frontend - Nginx]
    FE --> API[Node.js / Express Backend]
    API --> DB[(Amazon RDS MySQL)]
    subgraph EKS[Amazon EKS Cluster]
        FE
        API
    end


Then type `EOF` on a **new line** and press Enter. Send me the next screenshot.

## CI/CD Pipeline

```mermaid
flowchart TD
    A[GitHub Commit] --> B[Jenkins Checkout]
    B --> C[Backend Lint and Test]
    C --> D[Frontend Lint and Build]
    D --> E[Docker Image Build]
    E --> F[Trivy Security Scan]
    F --> G[Push Images to Amazon ECR]
    G --> H[Deploy to Amazon EKS]
    H --> I[Rollout Validation]

## Monitoring Architecture

```mermaid
flowchart TD
    A[Amazon EKS] --> B[Prometheus]
    B --> C[Grafana]
    C --> D[CPU and Memory]
    C --> E[Pod Status]
    C --> F[Cluster Resources]

## Security Practices

- Production containers run as non-root users.
- Application configuration is managed through Kubernetes Secrets.
- Database access is restricted to the application environment.
- Trivy scans container images for vulnerabilities.
- AWS IAM is used for cloud access.

## Monitoring

Prometheus collects Kubernetes metrics, while Grafana visualizes CPU, memory, pod status and cluster resource usage.

## Repository Structure

```text
BlogReact/
├── backend/
├── frontend/
├── database/
├── k8s/
├── Jenkinsfile
└── README.md

## Acknowledgement

The original blog application source was provided through the GUVI/HCL course. This repository documents the DevOps implementation and cloud deployment.

---

**Author – Yash Vardhan Raghav**
