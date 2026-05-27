# go-k8s-app

A minimal Go HTTP server, containerized with Docker and deployed to Kubernetes.

The server listens on port `8080` and responds to all requests with a greeting:

```
Hello from Go Kubernetes App 🚀
```

## Project structure

| File | Purpose |
| --- | --- |
| `main.go` | HTTP server with a single handler |
| `go.mod` | Go module definition (Go 1.25) |
| `Dockerfile` | Builds the container image |
| `deployment.yaml` | Kubernetes Deployment (2 replicas) |
| `service.yaml` | Kubernetes NodePort Service |

## Run locally

```bash
go run main.go
```

Then visit http://localhost:8080.

## Build and run with Docker

```bash
docker build -t go-k8s-app:v1 .
docker run -p 8080:8080 go-k8s-app:v1
```

## Deploy to Kubernetes

The Deployment uses `imagePullPolicy: Never`, so build the image into your
cluster's local Docker daemon first (e.g. Minikube: `eval $(minikube docker-env)`
before `docker build`).

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

The Service exposes the app on node port `30007`:

```bash
# Minikube
minikube service go-k8s-service

# or directly via a node IP
curl http://<node-ip>:30007
```

## Clean up

```bash
kubectl delete -f service.yaml
kubectl delete -f deployment.yaml
```
