# DevSecOps GitOps Project – React Application Deployment on Amazon EKS

## Overview

This project demonstrates an end-to-end DevSecOps and GitOps workflow for deploying a React application on Amazon EKS using GitLab CI/CD, Docker, Trivy, Helm, ArgoCD, and Kubernetes.

The objective of this project is to automate application delivery while integrating security scans and GitOps deployment practices.

---

## Architecture

```text
Developer
    │
    ▼
GitLab Repository
    │
    ▼
GitLab CI/CD Pipeline
    │
    ├── Build Stage
    ├── SonarQube Analysis
    ├── Docker Build
    ├── Trivy Security Scan
    └── Docker Push
    │
    ▼
Docker Hub
    │
    ▼
GitOps Repository (Helm Charts)
    │
    ▼
ArgoCD
    │
    ▼
Amazon EKS
```

---

## Technologies Used

| Tool         | Purpose                           |
| ------------ | --------------------------------- |
| GitLab       | Source Code Management            |
| GitLab CI/CD | Continuous Integration & Delivery |
| SonarQube    | Code Quality Analysis             |
| Docker       | Containerization                  |
| Trivy        | Vulnerability Scanning            |
| Docker Hub   | Container Registry                |
| Helm         | Kubernetes Package Management     |
| ArgoCD       | GitOps Deployment Tool            |
| Amazon EKS   | Managed Kubernetes Service        |
| Kubernetes   | Container Orchestration           |

---

## CI/CD Pipeline Stages

### 1. Build Stage

The application source code is compiled and dependencies are installed.

```bash
node -v
npm install
npm run build
```

Purpose:

* Install project dependencies
* Generate production build artifacts
* Validate build success

---

### 2. SonarQube Analysis

Static code analysis is performed using SonarQube.

```bash
sonar-scanner
```

Purpose:

* Detect code smells
* Identify bugs
* Evaluate code quality
* Maintain coding standards

---

### 3. Docker Build Stage

Builds the Docker image from the application source code.

```bash
docker build -t $IMAGE_NAME:$IMAGE_TAG .
```

Purpose:

* Package application and dependencies
* Create portable container image

Example:

```text
tetris-react:101
```

---

### 4. Trivy Security Scan

Scans the Docker image for vulnerabilities.

```bash
trivy image $IMAGE_NAME:$IMAGE_TAG
```

Purpose:

* Detect OS vulnerabilities
* Detect package vulnerabilities
* Improve container security

---

### 5. Docker Push Stage

Pushes the Docker image to Docker Hub.

```bash
docker login -u $DOCKER_USERNAME -p $DOCKER_PASSWORD

docker tag $IMAGE_NAME:$IMAGE_TAG \
$DOCKER_USERNAME/$IMAGE_NAME:$IMAGE_TAG

docker push \
$DOCKER_USERNAME/$IMAGE_NAME:$IMAGE_TAG
```

Purpose:

* Store versioned images
* Make images available for Kubernetes deployment

Example:

```text
naveenkannekanti83/tetris-react:101
```

---

## GitOps Workflow

A separate GitOps repository is used to store Helm charts and deployment configurations.

Repository Structure:

```text
tetris-react-gitops
│
└── tetris-react
    ├── Chart.yaml
    ├── values.yaml
    └── templates
```

### values.yaml

```yaml
image:
  repository: naveenkannekanti83/tetris-react
  tag: v1
```

When the image tag changes:

```yaml
image:
  repository: naveenkannekanti83/tetris-react
  tag: v2
```

and the changes are pushed to GitLab, ArgoCD automatically synchronizes the new version to the Kubernetes cluster.

---

## ArgoCD

ArgoCD continuously monitors the GitOps repository.

Responsibilities:

* Monitor Git repository
* Detect configuration changes
* Synchronize Kubernetes manifests
* Perform automated deployments

Benefits:

* Git as the single source of truth
* Automated deployments
* Easy rollback capability
* Declarative infrastructure management

---

## Amazon EKS

Amazon Elastic Kubernetes Service (EKS) is used as the Kubernetes platform.

Cluster Configuration:

```yaml
Cluster Name: devsecops-cluster
Node Type: t3.medium
Node Count: 1
Region: ap-south-1
```

Responsibilities:

* Run application workloads
* Manage containers
* Provide high availability
* Enable scalability

---

## Security Implementation

The project integrates security throughout the pipeline:

### SonarQube

* Static Application Security Testing (SAST)
* Code Quality Analysis

### Trivy

* Container Vulnerability Scanning
* OS Package Analysis
* Dependency Vulnerability Detection

---

## CI/CD Pipeline File

```yaml
stages:
  - build
  - sonarqube
  - docker-build-stage
  - trivy-scan
  - docker-push
```

Pipeline Flow:

```text
Build
  ↓
SonarQube
  ↓
Docker Build
  ↓
Trivy Scan
  ↓
Docker Push
```

---

## Learning Outcomes

Through this project, the following concepts were implemented:

* GitLab CI/CD Pipelines
* Docker Containerization
* SonarQube Integration
* Trivy Security Scanning
* Docker Hub Registry Management
* Helm Chart Creation
* GitOps Methodology
* ArgoCD Deployment Automation
* Kubernetes Workloads
* Amazon EKS Cluster Management

---

## Future Enhancements

* Terraform-based Infrastructure Provisioning
* KEDA Auto Scaling
* Prometheus Monitoring
* Grafana Dashboards
* Loki Log Aggregation
* AWS Load Balancer Controller
* Secrets Management using External Secrets Operator
* Multi-Environment Deployments (Dev, QA, Prod)

---

## Author

**Naveen Kannekanti**

Cloud / DevOps Engineer

Technologies:
AWS | Kubernetes | Docker | Helm | GitLab CI/CD | ArgoCD | GitOps | SonarQube | Trivy | Terraform

    
