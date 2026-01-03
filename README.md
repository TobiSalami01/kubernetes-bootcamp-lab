# Kubernetes Bootcamp – Minikube Lab

This project demonstrates core Kubernetes concepts using Minikube on macOS.

## What This Project Covers
- Kubernetes Deployments
- Pods and ReplicaSets
- Services (ClusterIP, NodePort, LoadBalancer behavior in Minikube)
- Manual scaling of applications
- Load balancing across Pods
- Rolling updates with zero downtime
- Rollbacks after failed deployments
- Debugging ImagePullBackOff errors

## Environment
- macOS
- Minikube (Docker driver)
- kubectl
- Kubernetes v1.33+

## Key Commands Used

### Scale the application
```bash
kubectl scale deployment kubernetes-bootcamp --replicas=4

