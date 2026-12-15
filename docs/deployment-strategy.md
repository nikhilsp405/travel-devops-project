
# Deployment Strategy – Travel DevOps Project

## 1. Overview

The project uses Jenkins and Docker to automate application deployment.

The Spring Boot application is packaged as a JAR file, converted into a Docker image and deployed as a container.

## 2. Deployment Flow

```text
Developer
    |
    v
GitHub
    |
    v
Jenkins Pipeline
    |
    v
Source Checkout
    |
    v
Maven Build
    |
    v
Docker Image Build
    |
    v
Database Readiness Check
    |
    v
Preserve Previous Container
    |
    v
Deploy New Container
    |
    v
Application Health Check
    |
    +-------------------+
    |                   |
  Success             Failure
    |                   |
    v                   v
Keep New Version    Rollback
```

## 3. Image Versioning

Docker images are tagged using the Jenkins build number.

Example:

- travel-app:v10
- travel-app:v11
- travel-app:v12

This helps identify which application version was built by each Jenkins execution.

## 4. Deployment Process

1. Jenkins detects changes in GitHub.
2. Jenkins checks out the source code.
3. Maven builds the application.
4. Docker creates a versioned image.
5. Jenkins verifies PostgreSQL readiness.
6. Jenkins preserves the existing application container.
7. Jenkins starts the new application container.
8. Jenkins checks the application health endpoint.
9. Jenkins reports deployment success or failure.

## 5. Application Configuration

The application receives database configuration through environment variables.

- SPRING_DATASOURCE_URL
- SPRING_DATASOURCE_USERNAME
- SPRING_DATASOURCE_PASSWORD

The database password is retrieved from Jenkins Credentials.

## 6. Health Verification

The application health endpoint is:

```text
http://localhost:8080/actuator/health
```

Jenkins retries the health check for a limited period before deciding whether deployment succeeded.

## 7. Deployment Failure

If the new container fails to start or does not become healthy:

- Jenkins removes the failed application container.
- Jenkins restores the previous container.
- Jenkins marks the pipeline as failed.

## 8. Current Deployment Environment

| Component | Configuration |
|---|---|
| Deployment Host | Local Ubuntu machine |
| Application Runtime | Docker |
| Application Port | 8080 |
| Database | PostgreSQL 16 |
| Database Container | travel-postgres |
| Application Container | travel-app |
| Docker Network | travel-network |
| CI/CD | Jenkins |

## 9. Deployment Strategy Limitations

The current deployment uses one application container and a short interruption can occur while replacing it.

It is not a zero-downtime deployment strategy.

The previous container is retained for rollback, but this is a local learning implementation rather than a production-grade deployment platform.

## 10. Future Deployment Improvements

- Store Docker images in AWS ECR.
- Deploy containers using AWS ECS.
- Learn Kubernetes Deployments and Services.
- Explore AWS EKS.
- Introduce load balancing and rolling deployment after evaluating infrastructure costs.
- Add monitoring and deployment notifications.

## 11. Current Status

Automated local deployment, health verification and rollback have been implemented and tested.
