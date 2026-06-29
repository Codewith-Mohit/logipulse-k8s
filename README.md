# LogiPulse Kubernetes Setup

This repository contains the Kubernetes manifests and Helm chart used to deploy the LogiPulse application locally with k3d.

## Overview

The setup includes:
- Namespace and shared infrastructure (RabbitMQ, SQL Server)
- Frontend deployment and service
- Backend services deployed through Helm
- Ingress routing for frontend and API endpoints

## Prerequisites

Make sure these tools are available:
- Docker
- kubectl
- Helm
- k3d

## Directory Structure

- base/ - base Kubernetes resources such as namespace, RabbitMQ, SQL Server, secrets, configmaps
- charts/logipulse-service/ - Helm chart for backend services
- frontend.yaml - frontend deployment and service
- ingress.yaml - ingress rules for routing

## Typical Deployment Flow

1. Create or start the k3d cluster
2. Apply the base resources
3. Build and import images into k3d
4. Install or upgrade the Helm releases
5. Verify pods, services, and ingress

Example:

```bash
kubectl apply -f base
kubectl apply -f frontend.yaml
kubectl apply -f ingress.yaml

helm upgrade --install catalog-service ./charts/logipulse-service -n logipulse
helm upgrade --install order-api ./charts/logipulse-service -n logipulse
helm upgrade --install frontend-ui ./charts/logipulse-service -n logipulse
```

## Useful Commands

### Cluster and namespace
```bash
kubectl get nodes
kubectl get ns
kubectl get pods -n logipulse
kubectl get svc -n logipulse
kubectl get ingress -n logipulse
```

### Helm
```bash
helm list -A
helm status <release-name> -n logipulse
helm upgrade --install <release-name> ./charts/logipulse-service -n logipulse
helm uninstall <release-name> -n logipulse
```

### Logs and debugging
```bash
kubectl logs -n logipulse deploy/<deployment-name> --tail=200
kubectl describe pod -n logipulse <pod-name>
kubectl describe deployment -n logipulse <deployment-name>
kubectl get events -n logipulse --sort-by=.metadata.creationTimestamp
```

### Port-forwarding for local testing
```bash
kubectl port-forward -n logipulse svc/logipulse-ui-service 8080:80
kubectl port-forward -n logipulse svc/catalog-service 8081:8080
kubectl port-forward -n logipulse svc/order-api 8082:8080
```

## Notes

The frontend uses nginx and was updated to target Kubernetes service names instead of Docker Compose hostnames.
The backend chart uses environment variables such as:
- `RABBITMQ_HOST`
- `JWT_SECRET`
- `SQL_CONNECTIONSTRING`

## Troubleshooting Summary

If a pod fails:
1. Check pod status
2. Read pod logs
3. Describe the pod and deployment
4. Verify the image exists in k3d
5. Verify service DNS and env variables
