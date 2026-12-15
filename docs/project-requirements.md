
# Travel DevOps Project – Requirements

## 1. Project Objective

Build an end-to-end DevOps workflow for a Java Spring Boot application.

The project should automate application building, containerization, deployment, health verification and rollback.

## 2. Functional Requirements

### Application

- Develop a REST API using Java 17 and Spring Boot.
- Support retrieving users.
- Support creating users.
- Store user information in PostgreSQL.
- Expose an application health endpoint.

### CI/CD

- Store application source code in GitHub.
- Use Jenkins to automate the pipeline.
- Checkout source code from the main branch.
- Build the application using Maven.
- Build a Docker image.
- Deploy the new application container.
- Verify application health.
- Roll back if deployment fails.

### Database

- Use PostgreSQL 16.
- Store application data persistently.
- Connect the application and database through a Docker network.
- Keep database credentials outside source code.

## 3. Infrastructure Requirements

| Component | Requirement |
|---|---|
| Operating System | Ubuntu Linux |
| Java | Java 17 for application |
| Jenkins runtime | Java 21 |
| Build Tool | Maven |
| Container Runtime | Docker |
| Database | PostgreSQL 16 |
| Version Control | Git and GitHub |
| CI/CD | Jenkins |

## 4. Security Requirements

- Do not hardcode database passwords in source code.
- Store database credentials in Jenkins Credentials.
- Do not commit GitHub access tokens.
- Use environment variables for application configuration.
- Restrict access to services and ports where practical.

## 5. Reliability Requirements

- Use Docker volumes for database persistence.
- Check database readiness before deployment.
- Verify application health after deployment.
- Preserve the previous application container during deployment.
- Implement rollback for failed deployments.

## 6. Cost Requirements

- Avoid unnecessary paid AWS resources.
- Perform cost and free-tier eligibility checks before cloud deployment.
- Prefer local tools and environments for learning.
- Do not create EKS, NAT Gateway, RDS or load balancer resources without reviewing their costs first.

## 7. Future Requirements

The following are planned learning and implementation activities:

- Terraform infrastructure automation.
- AWS ECR image registry.
- AWS ECS container deployment.
- Kubernetes fundamentals.
- AWS EKS.
- Prometheus and Grafana monitoring.
- Cloud deployment after cost evaluation.

## 8. Current Status

The Spring Boot application, PostgreSQL integration, Docker setup, Jenkins pipeline, health checks and rollback testing have been implemented locally.

The AWS and Kubernetes components are planned, not yet deployed.
