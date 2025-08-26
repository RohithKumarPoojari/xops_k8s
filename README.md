# xops_k8s_practice

This repository contains a simple Kubernetes setup for deploying a Spring Boot application. It demonstrates the creation of a Deployment, Pods, and a Service.

## Nodes
![Nodes](screenshots/nodes.png)

## Deployment
![Deployment](screenshots/deployment.png)

## Pods
![Pods](screenshots/pods.png)

## Service
![Service](screenshots/service.png)


## Output

![Service](screenshots/output.png)

- The application can be tested locally using `kubectl port-forward`:
```bash
kubectl port-forward svc/my-service 8080:8080
```

