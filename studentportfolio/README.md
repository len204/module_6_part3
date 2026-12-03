# Lenard Serapio's Module 6 Sprint 3
Pixel River Financial Bank Application
Docker Compose > Kubernetes > CI/CD

# Part 1-3
## Part 1 
- deploy.sh used idempotent Docker Compose deployment w/ health checks and nginx logs

## Part 2
- K8s includes 10 pods with 5 Deployments/Stateful, 5 services, ConfigMap, Secret and 2HPAs.

## Part 3
- argocd/argocd-application.yaml, Argo CD watches gitops repo, kubectl apply -f argocd/argocd-application.yaml.

# Services
- Backend (Flask:5000), Transactions (Express:3000), studentportfolio (static:80), mongo (StatefulSet:27017), nginx(Gateway/NordPort:30080).

# GitHub
- github.com/Len204