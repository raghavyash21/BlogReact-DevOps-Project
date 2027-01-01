# 🚀 Production-Level Three-Tier Blog Application on Amazon EKS

<h2 align="center">Cloud-Native Deployment | Automated CI/CD | Kubernetes | AWS</h2>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Cloud-orange?logo=amazonaws" />
  <img src="https://img.shields.io/badge/Amazon-EKS-FF9900?logo=amazoneks" />
  <img src="https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker" />
  <img src="https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins" />
  <img src="https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes" />
  <img src="https://img.shields.io/badge/Trivy-Security-1904DA" />
  <img src="https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus" />
  <img src="https://img.shields.io/badge/Grafana-Dashboards-F46800?logo=grafana" />
</p>

<p align="center">
  <strong>LIVE APPLICATION</strong><br/>
  <a href="http://a40129e7a772e4cdc880754c914d2422-956868843.ap-south-1.elb.amazonaws.com">
    🌐 Open Deployed Blog Application
  </a>
</p>

---

# 📌 PROJECT OVERVIEW

This project demonstrates the deployment of a production-oriented three-tier blog application on **Amazon Elastic Kubernetes Service (Amazon EKS)**.

The application is built around three independent layers:

- **Presentation Layer:** React frontend served through Nginx.
- **Application Layer:** Node.js and Express REST API.
- **Database Layer:** MySQL database hosted on Amazon RDS.

The DevOps implementation includes Docker containerization, Jenkins CI/CD automation, Amazon ECR image management, Trivy vulnerability scanning, Kubernetes orchestration, and Prometheus-Grafana monitoring.

---

# 🛠️ TECHNOLOGY STACK

| Layer | Technologies |
|---|---|
| Frontend | React, Vite, Nginx |
| Backend | Node.js, Express.js |
| Database | Amazon RDS MySQL |
| Containers | Docker |
| Orchestration | Amazon EKS, Kubernetes |
| CI/CD | Jenkins |
| Container Registry | Amazon ECR |
| Security | Trivy |
| Monitoring | Prometheus, Grafana |
| Cloud Platform | Amazon Web Services |

---

# 🏗️ 01 — APPLICATION ARCHITECTURE

The application follows a three-tier architecture with separate frontend, backend, and database layers.

```mermaid
flowchart TB
    USER(["👤 USER / BROWSER"])
    LB["🌐 AWS LOAD BALANCER"]

    subgraph EKS["☸️ AMAZON EKS CLUSTER"]
        direction TB
        FE["🖥️ REACT FRONTEND"]
        NG["NGINX WEB SERVER"]
        API["⚙️ NODE.JS / EXPRESS API"]
        FE --> NG
        NG --> API
    end

    DB[("🗄️ AMAZON RDS MYSQL")]

    USER --> LB
    LB --> FE
    API --> DB

    style USER fill:#dbeafe,stroke:#2563eb,color:#111827
    style LB fill:#fef3c7,stroke:#d97706,color:#111827
    style FE fill:#d1fae5,stroke:#059669,color:#111827
    style NG fill:#d1fae5,stroke:#059669,color:#111827
    style API fill:#ede9fe,stroke:#7c3aed,color:#111827
    style DB fill:#fee2e2,stroke:#dc2626,color:#111827
```

### Application Request Flow

1. User accesses the public application URL.
2. AWS Load Balancer routes traffic to the frontend.
3. React frontend communicates with the backend API.
4. Node.js backend processes API requests.
5. Backend connects to Amazon RDS MySQL.

---

# 🔄 02 — JENKINS CI/CD PIPELINE

The Jenkins pipeline automates the software delivery workflow from GitHub source-code checkout to deployment on Amazon EKS.

```mermaid
flowchart TD
    A(["👨‍💻 Developer"])
    B["GitHub Repository"]
    C["Jenkins CI/CD"]
    D["Backend Lint & Test"]
    E["Frontend Lint & Build"]
    F["Docker Image Build"]
    G["Trivy Security Scan"]
    H["Push Images to Amazon ECR"]
    I["Deploy to Amazon EKS"]
    J["Kubernetes Rollout Validation"]
    K(["✅ Successful Deployment"])

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K

    style A fill:#dbeafe,stroke:#2563eb,color:#111827
    style C fill:#fee2e2,stroke:#dc2626,color:#111827
    style G fill:#fef3c7,stroke:#d97706,color:#111827
    style K fill:#d1fae5,stroke:#059669,color:#111827
```

### Pipeline Stages

| Stage | Operation |
|---|---|
| 01 | Checkout source code from GitHub |
| 02 | Backend linting and test-stage commands |
| 03 | Frontend linting and production build |
| 04 | Build Docker images |
| 05 | Scan images using Trivy |
| 06 | Push images to Amazon ECR |
| 07 | Deploy updated images to Amazon EKS |
| 08 | Validate Kubernetes rollout |

<blockquote>
<strong>Latest Pipeline Result:</strong> Jenkins Build #3 completed successfully, including image publishing and Kubernetes deployment.
</blockquote>

---

# ☸️ 03 — KUBERNETES DEPLOYMENT ARCHITECTURE

The application is deployed inside the `blog-app` namespace with independent Kubernetes Deployments and Services.

```mermaid
flowchart TB
    LB["🌐 PUBLIC LOAD BALANCER"]

    subgraph EKS["AMAZON EKS CLUSTER"]
        subgraph NS["NAMESPACE: blog-app"]
            FS["Frontend Service"]
            BS["Backend Service"]

            subgraph FRONT["Frontend Deployment"]
                F1["Frontend Pod 1"]
                F2["Frontend Pod 2"]
            end

            subgraph BACK["Backend Deployment"]
                B1["Backend Pod 1"]
                B2["Backend Pod 2"]
            end

            FS --> F1
            FS --> F2
            BS --> B1
            BS --> B2
        end
    end

    RDS[("Amazon RDS MySQL")]

    LB --> FS
    F1 --> BS
    F2 --> BS
    B1 --> RDS
    B2 --> RDS
```

### Deployment Configuration

| Resource | Configuration |
|---|---|
| EKS Cluster | blog-eks-cluster |
| Namespace | blog-app |
| Frontend Deployment | blog-frontend |
| Backend Deployment | blog-backend |
| Frontend Replicas | 2 |
| Backend Replicas | 2 |
| Public Service | blog-frontend-public |
| Database | Amazon RDS MySQL |

---

# 📊 04 — MONITORING & OBSERVABILITY

Prometheus and Grafana provide visibility into Kubernetes cluster health and resource utilization.

```mermaid
flowchart TB
    subgraph EKS["AMAZON EKS"]
        APP["Application Pods"]
        NODES["Worker Nodes"]
        KSM["Kube State Metrics"]
        NE["Node Exporter"]
    end

    PROM[("📈 PROMETHEUS")]

    GRAF["📊 GRAFANA DASHBOARDS"]

    APP --> PROM
    NODES --> NE
    NE --> PROM
    KSM --> PROM
    PROM --> GRAF

    GRAF --> CPU["CPU UTILIZATION"]
    GRAF --> MEM["MEMORY USAGE"]
    GRAF --> POD["POD HEALTH"]
    GRAF --> CLUSTER["CLUSTER RESOURCES"]
```

### Monitoring Capabilities

- CPU and memory utilization.
- Kubernetes pod status.
- Worker-node resource metrics.
- Cluster-level monitoring.
- Application workload visibility.

---

# 🔐 05 — SECURITY IMPLEMENTATION

Security measures implemented in the deployment:

- Multi-stage Docker builds.
- Non-root application container execution.
- Kubernetes Secrets for sensitive configuration.
- AWS IAM-based cloud access.
- Trivy container image vulnerability scanning.
- Container health checks.

---

# ☁️ 06 — AWS INFRASTRUCTURE

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | DevOps server |
| Amazon EKS | Kubernetes orchestration |
| Amazon ECR | Private container image registry |
| Amazon RDS | Managed MySQL database |
| AWS Load Balancer | Public application access |
| AWS IAM | Cloud identity and permissions |

---

# 📁 07 — REPOSITORY STRUCTURE

```text
BlogReact-DevOps-Project/
│
├── backend/
│   ├── Dockerfile
│   └── Node.js application
│
├── frontend/
│   ├── Dockerfile
│   └── React application
│
├── database/
│
├── Jenkinsfile
│
└── README.md
```

---

# ✅ 08 — DEPLOYMENT RESULTS

The following implementation milestones have been achieved:

- [x] Application containerization using Docker.
- [x] Frontend and backend Docker images built.
- [x] Amazon ECR image repositories configured.
- [x] Amazon EKS cluster deployment.
- [x] Amazon RDS MySQL integration.
- [x] Jenkins CI/CD pipeline configured.
- [x] Trivy security scanning integrated.
- [x] Automated EKS deployment through Jenkins.
- [x] Prometheus and Grafana monitoring configured.
- [x] Successful Jenkins Build #3.

<p align="center">
  <strong>🚀 APPLICATION IS LIVE ON AMAZON EKS</strong><br/><br/>
  <a href="http://a40129e7a772e4cdc880754c914d2422-956868843.ap-south-1.elb.amazonaws.com">
    Visit Live Application →
  </a>
</p>

---

# 🙏 ACKNOWLEDGEMENT

The original blog application source code was provided through the GUVI/HCL course. This project documents the DevOps implementation, containerization, CI/CD automation, AWS infrastructure deployment, security scanning, and monitoring.

---

<p align="center">
  <strong>AUTHOR</strong><br/>
  <h3>Yash Vardhan Raghav</h3>
  <em>Cloud & DevOps Project</em>
</p>
