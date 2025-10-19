 Blue-Green Deployment on Kubernetes

This project demonstrates how to implement a **Blue-Green Deployment strategy** on a **multi-node Kubernetes cluster** to achieve **zero-downtime application updates**.  
The setup runs two environments — **Blue (current version)** and **Green (new version)** — in parallel, allowing seamless traffic switching and instant rollback using Kubernetes Services.

---

 Project Overview

- **Cluster Setup:** Multi-node Kubernetes cluster (can be on Minikube, EKS, GKE, or AKS).  
- **Deployment Strategy:** Blue-Green Deployment for zero-downtime upgrades.  
- **Components Used:**  
  - Kubernetes **Deployments** for managing app replicas  
  - Kubernetes **Services** for traffic routing  
  - **Label selectors** for switching between Blue and Green environments  
  - Optional: **Horizontal Pod Autoscaler (HPA)** for auto-scaling  

---

 Deployment Steps

 1. Apply the Blue Deployment (current version)
```bash
kubectl apply -f blue-deployment.yaml
