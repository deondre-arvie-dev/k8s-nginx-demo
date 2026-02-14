# Kubernetes Demo Project — Nginx App with Autoscaling

## Overview
This project demonstrates deploying a simple **nginx web app** on **Google Kubernetes Engine (GKE)** with **Horizontal Pod Autoscaling (HPA)**.  
It shows core Kubernetes concepts: **Deployments, Pods, Services, and Autoscaling**.

---

## Quick Facts
- **GCP Project ID:** project-40dcb480-6e7e-403c-886  
- **Cluster Zone:** us-east1-b  
- **Nodes:** 1 (autoscaling 1–3)  
- **App:** nginx web server  
- **Public IP:** EXTERNAL-IP from LoadBalancer service  

---

## Architecture

[ LoadBalancer EXTERNAL-IP ]
|
[ Service ]
|
[ Horizontal Pod Autoscaler ]
|
[ Deployment / Pods ]
|
[ Worker Node (VM) ]


- **Deployment → Pods:** Runs nginx containers  
- **Service → LoadBalancer:** Publicly exposes app  
- **HPA:** Automatically scales pods based on CPU  

---

## Screenshots

### Pods Running
![Pods](01_pods.png)

### Service LoadBalancer
![Service](02_service.png)

### Horizontal Pod Autoscaler (HPA)
![HPA](03_hpa.png)

---

## Summary
- Cluster is live and publicly accessible ✅  
- Nginx app automatically scales with load ✅  
- Demonstrates **real SRE / cloud skills** ✅  
