## Objective
Deploy and manage applications in Kubernetes using Minikube, kubectl, and Docker.

## Steps

### 1. Start Minikube
```bash
minikube start
kubectl get nodes
### 2. Apply Deployment
bash
Copy code
kubectl apply -f deployment.yaml
kubectl get pods
### 3. Apply Service
bash
Copy code
kubectl apply -f service.yaml
kubectl get services
### 4. Access Application
bash
Copy code
minikube service myapp-service
### 5. Scale Deployment
bash
Copy code
kubectl scale deployment myapp-deployment --replicas=4
kubectl get pods
### 6. Logs / Describe
bash
Copy code
kubectl describe pod <pod-name>
kubectl logs <pod-name>