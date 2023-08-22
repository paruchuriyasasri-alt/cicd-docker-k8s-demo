# CI/CD, Docker & Kubernetes Demo

A reference project demonstrating CI/CD pipelines, Docker containerization, Kubernetes deployments, and Terraform infrastructure-as-code for a Spring Boot microservice.

## What's Included

```
├── app/                    # Sample Spring Boot app
├── docker/                 # Dockerfile + docker-compose
├── k8s/                    # Kubernetes manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   └── hpa.yaml
├── terraform/              # AWS EKS infrastructure
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── Jenkinsfile             # Jenkins CI/CD pipeline
├── .github/workflows/      # GitHub Actions CI/CD
└── helm/                   # Helm chart
```

## Tech Stack

- **App:** Java 17, Spring Boot 3.x
- **Containerization:** Docker, Docker Compose
- **Orchestration:** Kubernetes (EKS/AKS)
- **CI/CD:** Jenkins, GitHub Actions
- **IaC:** Terraform (AWS EKS)
- **Package Manager:** Helm

## Quick Start

### Build & Run with Docker
```bash
cd app && mvn clean package -DskipTests
docker build -t demo-app:latest -f docker/Dockerfile .
docker-compose -f docker/docker-compose.yml up
```

### Deploy to Kubernetes
```bash
kubectl apply -f k8s/
```

### Provision Infrastructure
```bash
cd terraform
terraform init
terraform plan
terraform apply
```
