# Kubernetes Nginx Deployment - Reference Notes

## 1. Start Minikube Cluster
```bash
minikube start
```
### Description:
- Starts a local Kubernetes cluster using Minikube
- Useful for development and testing on your own machine

---

## 2. Create Deployment using Nginx Image
```bash
kubectl create deployment hello-nginx --image=nginx
```
### Description:
- Creates a deployment named `hello-nginx`
- Uses the official `nginx` Docker image
- Automatically creates a Pod and manages it via Deployment

---

## 3. Expose the Deployment as a Service
```bash
kubectl expose deployment hello-nginx --type=NodePort --port=80
```
### Description:
- Exposes the `hello-nginx` deployment as a Kubernetes Service
- `--type=NodePort` allows external access using a port on the node (30000–32767)
- `--port=80` specifies the target port on the container (Nginx default)

---

## 4. Access the Service via Minikube
```bash
minikube service hello-nginx
```
### Description:
- Opens the exposed service in a web browser
- Provides the URL to access the Nginx server running inside Kubernetes

---

## Helpful Commands
```bash
kubectl get pods           # Check running pods
kubectl get deployments    # Check deployments
kubectl get services       # Check exposed services
kubectl delete service hello-nginx      # Delete service
kubectl delete deployment hello-nginx   # Delete deployment
```

---

## Visualization
```
Client (Browser) → Minikube Node IP:Port → Kubernetes Service (NodePort) → Pod → Nginx Container
```

---

## Requirements
- Minikube installed
- kubectl installed
- Virtualization enabled (e.g., Hyper-V, VirtualBox, Docker)

---

## Notes
- `kubectl` is the CLI to interact with the Kubernetes cluster
- A **Deployment** ensures that the desired number of Pod replicas are running
- A **Service** provides stable networking to access the pods
- `minikube service` command is a helper for opening services locally

---

> 📝 You can push this file to GitHub as a reference for your Kubernetes practice.

