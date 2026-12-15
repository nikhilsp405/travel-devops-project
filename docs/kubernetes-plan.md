
# Kubernetes Implementation Plan – Travel DevOps Project

## 1. Objective

Learn Kubernetes fundamentals and deploy the existing Travel Spring Boot application in a local Kubernetes environment.

The objective is to understand container orchestration before moving to Amazon EKS.

## 2. Why Kubernetes?

Docker runs containers, while Kubernetes manages containerized applications across a cluster.

Kubernetes provides:

- Container orchestration.
- Application scaling.
- Self-healing.
- Service discovery.
- Load balancing.
- Rolling updates.
- Rollback support.

## 3. Kubernetes Architecture

Kubernetes has two major parts:

### Control Plane

The control plane manages the Kubernetes cluster.

Important components:

- API Server
- Scheduler
- Controller Manager
- etcd

### Worker Node

Worker nodes run application workloads.

Important components:

- Kubelet
- Container Runtime
- Kube-proxy

## 4. Important Kubernetes Objects

| Object | Purpose |
|---|---|
| Pod | Smallest deployable Kubernetes unit |
| Deployment | Manages application replicas and updates |
| Service | Provides stable network access to Pods |
| ConfigMap | Stores non-sensitive configuration |
| Secret | Stores sensitive configuration |
| Namespace | Organizes Kubernetes resources |
| PersistentVolume | Represents persistent storage |
| PersistentVolumeClaim | Requests persistent storage |
| Ingress | Manages external HTTP/HTTPS routing |

## 5. Planned Local Environment

Use a local Kubernetes environment such as:

- Minikube
- Kind

The local environment will be used to learn Kubernetes without creating an AWS EKS cluster.

## 6. Travel Application Deployment

The existing Dockerized Spring Boot application will be used for Kubernetes practice.

Planned workflow:

1. Prepare the application image.
2. Create a Kubernetes Deployment.
3. Configure application environment variables.
4. Create a Service.
5. Verify Pod status.
6. Test application APIs.
7. Scale application replicas.
8. Perform rolling updates.
9. Test rollback.
10. Troubleshoot application failures.

## 7. Database Deployment Approach

The current PostgreSQL database runs locally in Docker.

For Kubernetes practice, database connectivity and persistence will be studied separately.

The database must use persistent storage, and passwords must be handled securely.

Do not deploy a production database without reviewing backup, persistence and security requirements.

## 8. Kubernetes Commands to Learn

Check cluster information:

```bash
kubectl cluster-info
```

List nodes:

```bash
kubectl get nodes
```

List Pods:

```bash
kubectl get pods
```

List Deployments:

```bash
kubectl get deployments
```

List Services:

```bash
kubectl get services
```

Describe a Pod:

```bash
kubectl describe pod <pod-name>
```

View Pod logs:

```bash
kubectl logs <pod-name>
```

Apply a manifest:

```bash
kubectl apply -f deployment.yaml
```

Delete resources:

```bash
kubectl delete -f deployment.yaml
```

## 9. Scaling and Deployment

Learn how to scale the application:

```bash
kubectl scale deployment travel-app --replicas=3
```

Check rollout status:

```bash
kubectl rollout status deployment/travel-app
```

View rollout history:

```bash
kubectl rollout history deployment/travel-app
```

Undo the previous rollout:

```bash
kubectl rollout undo deployment/travel-app
```

## 10. Troubleshooting Topics

Practice investigating:

- Pods stuck in Pending.
- CrashLoopBackOff.
- ImagePullBackOff.
- Container startup failures.
- Service connectivity issues.
- Application health check failures.
- Insufficient CPU or memory.
- Persistent volume problems.

## 11. Future EKS Integration

After understanding local Kubernetes:

- Learn EKS architecture.
- Understand EKS cluster networking.
- Learn IAM integration.
- Understand managed node groups.
- Learn how to deploy the Travel application.
- Evaluate AWS costs before creating an EKS cluster.

## 12. Current Status

Kubernetes deployment is planned.

The current application is running locally using Docker and Jenkins.
