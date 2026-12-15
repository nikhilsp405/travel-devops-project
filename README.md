
# Travel DevOps Project

## Project Overview

This project demonstrates an end-to-end DevOps workflow for a Java Spring Boot Travel application.

The project covers application development, PostgreSQL database integration, Docker containerization, Jenkins CI/CD automation, deployment verification, and rollback testing.

The next phase will explore AWS container services and Kubernetes.

## Architecture

### Current Implementation

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins CI/CD Pipeline
    |
    +--> Checkout Source Code
    |
    +--> Maven Build
    |
    +--> Docker Image Build
    |
    +--> PostgreSQL Readiness Check
    |
    +--> Deploy Application Container
    |
    +--> Application Health Check
    |
    +--> Automatic Rollback on Failure
    |
    v
Travel Application
    |
    v
PostgreSQL Database
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 17 | Application development |
| Spring Boot | Backend framework |
| Maven | Build automation |
| PostgreSQL 16 | Relational database |
| Docker | Application containerization |
| Jenkins | CI/CD automation |
| Git | Version control |
| GitHub | Source code management |
| Linux Ubuntu | Development environment |

## Application Features

- Spring Boot REST API
- PostgreSQL database integration
- User registration and retrieval
- Docker-based application deployment
- Application health monitoring endpoint

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | /api/users | Retrieve users |
| POST | /api/users | Create a user |
| GET | /actuator/health | Application health |

## Docker Implementation

The project uses two Docker containers:

- travel-app: Spring Boot application
- travel-postgres: PostgreSQL database

Both containers communicate through a custom Docker network:

`travel-network`

PostgreSQL data is persisted using a Docker volume:

`travel-postgres-data`

## Jenkins CI/CD Pipeline

The Jenkins pipeline automates the following stages:

1. Checkout source code from GitHub.
2. Build the Spring Boot application using Maven.
3. Create a versioned Docker image.
4. Verify PostgreSQL readiness.
5. Deploy the new application container.
6. Verify application health.
7. Restore the previous application container if deployment fails.

SCM polling is configured to check GitHub for changes every two minutes.

## Deployment and Rollback

The deployment process maintains the currently running application as a previous-version container before starting a new release.

If the new application fails its health check, Jenkins attempts to restore the previous version.

A deliberate deployment failure was tested using an invalid application JAR entrypoint. The Jenkins pipeline detected the failure and restored the previously running application.

## Project Implementation Status

### Completed

- [x] Spring Boot application setup
- [x] PostgreSQL database integration
- [x] REST API implementation
- [x] Dockerfile creation
- [x] Docker image and container setup
- [x] Docker network and persistent volume
- [x] GitHub repository integration
- [x] Jenkins installation and configuration
- [x] Maven build automation
- [x] Docker image build through Jenkins
- [x] Automated deployment
- [x] SCM polling
- [x] Application health checks
- [x] Previous-version retention
- [x] Automatic rollback failure test

### Planned

- [ ] Terraform infrastructure automation
- [ ] AWS ECR image repository
- [ ] AWS ECS deployment
- [ ] Kubernetes fundamentals and local practice
- [ ] AWS EKS architecture and deployment
- [ ] Prometheus and Grafana monitoring
- [ ] Cloud deployment after cost evaluation

## Future AWS Architecture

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
   +------ ECS
   |
   +------ EKS
              |
              v
         Kubernetes
              |
              v
         Travel App
```

## Local Development

### Prerequisites

- Ubuntu Linux
- Java 17
- Maven
- Git
- Docker
- PostgreSQL

### Build Application

```bash
chmod +x mvnw
./mvnw clean package -DskipTests
```

### Build Docker Image

```bash
docker build -t travel-app:local .
```

### Run Application

The application requires database connection environment variables.

Example:

```bash
DB_URL=jdbc:postgresql://localhost:5433/travel_db \
DB_USERNAME=traveluser \
DB_PASSWORD='YOUR_DATABASE_PASSWORD' \
java -jar target/travel-app-0.0.1-SNAPSHOT.jar
```

For Docker deployment, the application connects to PostgreSQL using the Docker network hostname `travel-postgres`.

## Security Considerations

- Database passwords are managed through Jenkins credentials.
- Sensitive credentials must not be committed to GitHub.
- Environment-specific configuration is kept outside source code.
- AWS resources will be evaluated for cost before deployment.

## Project Goal

The goal is to build practical DevOps experience by implementing application delivery, containerization, CI/CD, deployment recovery, infrastructure automation, cloud container services, and monitoring.

This repository documents both completed implementation work and future learning milestones.
