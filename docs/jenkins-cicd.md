
# Jenkins CI/CD – Travel DevOps Project

## 1. Overview

Jenkins automates the build and deployment process for the Travel Spring Boot application.

The pipeline is defined as code using a Jenkinsfile stored in the GitHub repository.

## 2. Jenkins Environment

| Component | Configuration |
|---|---|
| Operating System | Ubuntu Linux |
| Jenkins Port | 8081 |
| Jenkins URL | http://localhost:8081 |
| Job Name | travel-app-pipeline |
| Source Repository | GitHub |
| Branch | main |
| Pipeline File | Jenkinsfile |

## 3. Pipeline Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
SCM Polling
    |
    v
Jenkins
    |
    v
Checkout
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
Deploy New Container
    |
    v
Health Check
    |
    +------------------+
    |                  |
  Success            Failure
    |                  |
    v                  v
Keep New Version   Rollback
```

## 4. Pipeline Stages

### Stage 1: Checkout

Jenkins retrieves source code from the GitHub main branch.

Repository:

https://github.com/nikhilsp405/travel-devops-project

### Stage 2: Build

Jenkins executes:

```bash
chmod +x mvnw
./mvnw clean package -DskipTests
```

This generates the Spring Boot JAR file.

### Stage 3: Docker Build

Jenkins builds a versioned Docker image:

```bash
docker build -t travel-app:v${BUILD_NUMBER} .
```

`BUILD_NUMBER` is a Jenkins environment variable that identifies the current build.

### Stage 4: Deploy

Before deployment, Jenkins:

1. Checks the Docker network.
2. Checks whether PostgreSQL is running.
3. Verifies PostgreSQL network connectivity.
4. Waits for PostgreSQL readiness.
5. Checks whether the current application is running.
6. Preserves the current application container.
7. Starts the new application container.

### Stage 5: Health Check

Jenkins checks:

```bash
curl -fsS http://localhost:8080/actuator/health
```

It waits for the application to become healthy.

If the health check succeeds, deployment is successful.

If it fails, Jenkins attempts rollback.

## 5. Jenkins Credentials

The database password is stored in Jenkins Credentials.

Credential ID:

`travel-db-password`

Credential type:

Secret text

The Jenkinsfile accesses it using:

```groovy
withCredentials([string(
    credentialsId: 'travel-db-password',
    variable: 'DB_PASSWORD'
)]) {
    // Deployment commands
}
```

The password is not hardcoded in the Jenkinsfile or application source code.

## 6. Automatic SCM Polling

The Jenkinsfile uses:

```groovy
triggers {
    pollSCM('H/2 * * * *')
}
```

This instructs Jenkins to check the GitHub repository approximately every two minutes.

When it detects a relevant change, Jenkins triggers a new build.

## 7. Concurrent Build Protection

The pipeline uses:

```groovy
options {
    disableConcurrentBuilds()
}
```

This prevents multiple executions of this deployment pipeline from running simultaneously.

It helps avoid two deployments competing for the same application container and port.

## 8. Docker Permissions

The Jenkins service user requires Docker access to build images and manage containers.

The local Jenkins user was added to the Docker group.

Note: Docker group membership grants highly privileged access to the host. This configuration is for the local learning environment.

## 9. Pipeline Verification

The following have been verified:

- GitHub checkout.
- Maven build.
- Docker image creation.
- PostgreSQL readiness verification.
- Application deployment.
- Application health check.
- REST API availability.
- SCM polling.
- Automatic rollback after a deliberately failed deployment.

## 10. Current Status

The Jenkins CI/CD pipeline is implemented locally on Ubuntu.

The pipeline builds, deploys and verifies the Spring Boot application using Docker.
