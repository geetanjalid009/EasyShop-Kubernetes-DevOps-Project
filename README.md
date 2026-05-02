# EasyShop Kubernetes DevOps Project

## Project Overview
EasyShop is a Kubernetes-based DevOps project deployed on AWS EC2 using kind.  
It demonstrates core Kubernetes concepts including Deployments, Services, ConfigMaps, Secrets, PV/PVC, StatefulSet, Probes, Metrics Server, HPA, and Helm.

## Architecture
User → Frontend Service → Frontend Pods → Backend Service → Backend Pods → MySQL StatefulSet

## Tools Used
- AWS EC2
- Docker
- kind
- Kubernetes
- kubectl
- Helm
- Metrics Server
- HPA
- MySQL

## Kubernetes Concepts Covered
- Namespace
- Pods
- Deployments
- Services
- ConfigMap
- Secret
- Persistent Volume
- Persistent Volume Claim
- StatefulSet
- Resource Requests and Limits
- Liveness and Readiness Probes
- Metrics Server
- Horizontal Pod Autoscaler
- Helm Chart

## Deployment Commands

### Apply Kubernetes Manifests
```bash
kubectl apply -f k8s/
