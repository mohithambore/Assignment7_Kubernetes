# Assignment 7 - Kubernetes Deployment using Minikube

This project deploys the previous Flask backend and Express frontend application on a local Kubernetes cluster using Minikube.

## Applications

- Flask Backend: Port 5000
- Express Frontend: Port 3000

## Kubernetes Objects Created

- Backend Deployment
- Backend ClusterIP Service
- Frontend Deployment
- Frontend NodePort Service

## Commands Used

```bash
minikube start --driver=docker
kubectl get nodes

eval $(minikube docker-env)

docker build -t flask-backend:latest ./backend
docker build -t express-frontend:latest ./frontend

kubectl apply -f k8s/

kubectl get deployments
kubectl get pods
kubectl get svc

kubectl port-forward service/express-frontend-service 3000:3000
kubectl port-forward service/flask-backend-service 5000:5000
# Assignment7_Kubernetes
