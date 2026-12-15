
# Travel DevOps Project – Architecture

## 1. Architecture Overview

The project uses a Java Spring Boot application, PostgreSQL database, Docker containers and Jenkins CI/CD pipeline.

The current implementation runs locally on Ubuntu Linux.

## 2. Current Architecture

```text
                  Developer
                      |
                      v
                 GitHub Repo
                      |
                SCM Polling
                      |
                      v
                   Jenkins
                      |
              Checkout Source
                      |
                      v
                 Maven Build
                      |
                      v
                Docker Build
                      |
                      v
             PostgreSQL Readiness
                      |
                      v
              Docker Deployment
                      |
                 Health Check
                      |
             +--------+--------+
             |                 |
           Success           Failure
             |                 |
             v                 v
       Keep New Version    Restore Previous
             |                 |
             +--------+--------+
                      |
                      v
                Travel App
                      |
                      v
                 PostgreSQL
```

## 3. Application Architecture

### Backend

- Java 17
- Spring Boot
- Spring Data JPA
- Maven

### Database

- PostgreSQL 16
- Database name: travel_db
- Database user: traveluser

### REST API

| HTTP Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/users | Retrieve users |
| POST | /api/users | Create users |
| GET | /actuator/health | Health verification |

## 4. Docker Architecture

Two primary containers are used.

### Application Container

- Container name: travel-app
- Image: travel-app:v12 (example of a deployed version)
- Application port: 8080
- Runtime: Eclipse Temurin Java 17 JRE

### Database Container

- Container name: travel-postgres
- Image: postgres:16
- Host port: 5433
- Container port: 5432

### Docker Network

Network name: travel-network

The application connects to PostgreSQL using:

jdbc:postgresql://travel-postgres:5432/travel_db

Docker's internal DNS resolves the PostgreSQL container name.

### Persistent Storage

Docker volume:

travel-postgres-data

The volume preserves database data when the PostgreSQL container is stopped or recreated.

## 5. Jenkins Architecture

Jenkins runs locally on Ubuntu Linux.

- Jenkins URL: http://localhost:8081
- Job name: travel-app-pipeline
- Source repository: GitHub
- Branch: main
- Pipeline definition: Jenkinsfile

Jenkins executes checkout, Maven build, Docker image build and deployment stages.

SCM polling checks the repository every two minutes.

## 6. Deployment Architecture

The pipeline creates versioned Docker images using the Jenkins build number.

Example:

travel-app:v10
travel-app:v11
travel-app:v12

Before deployment, the existing application container is renamed to:

travel-app-previous

The new application starts using port 8080.

The pipeline checks the health endpoint before considering deployment successful.

## 7. Rollback Architecture

If the new application fails to start or its health check fails:

1. Remove the failed application container.
2. Ensure the previous container is connected to travel-network.
3. Rename the previous container to travel-app.
4. Start the previous container.
5. Jenkins marks the deployment as failed.

A deliberate failed deployment was tested and the previous v12 container was restored.

## 8. Future AWS Architecture

The planned cloud architecture is:

```text
GitHub
   |
   v
Jenkins
   |
   v
Docker Build
   |
   v
AWS ECR
   |
   +---------- ECS
   |
   +---------- EKS
                  |
                  v
              Kubernetes
                  |
                  v
              Travel App
```

AWS infrastructure will be considered only after evaluating cost and free-tier eligibility.

## 9. Architecture Goals

- Automate application delivery.
- Maintain consistent container environments.
- Separate application and database workloads.
- Preserve database data.
- Verify deployment health.
- Support recovery from failed deployments.
- Prepare for future cloud-native deployment.
