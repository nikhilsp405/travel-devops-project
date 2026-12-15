
# Travel DevOps Project – Implementation Plan

## Phase 1: Application Development

- [x] Create Java Spring Boot application.
- [x] Configure Maven.
- [x] Create User entity.
- [x] Create UserRepository.
- [x] Create UserController.
- [x] Configure PostgreSQL connection.
- [x] Implement GET /api/users.
- [x] Implement POST /api/users.
- [x] Configure Spring Boot Actuator health endpoint.
- [x] Test application locally.

## Phase 2: Database Setup

- [x] Install and configure PostgreSQL 16 using Docker.
- [x] Create travel_db database.
- [x] Configure database user.
- [x] Create Docker volume for persistent storage.
- [x] Verify database connectivity.
- [x] Connect application to PostgreSQL.

## Phase 3: Docker Implementation

- [x] Create Dockerfile.
- [x] Build application Docker image.
- [x] Create Docker network.
- [x] Run PostgreSQL container.
- [x] Run Spring Boot application container.
- [x] Verify application-to-database communication.
- [x] Test REST APIs through Docker.

## Phase 4: Git and GitHub

- [x] Initialize Git repository.
- [x] Configure GitHub remote repository.
- [x] Create .gitignore.
- [x] Push application source code.
- [x] Push Jenkinsfile and project documentation.

## Phase 5: Jenkins CI/CD

- [x] Install Jenkins locally.
- [x] Configure Java 21 for Jenkins.
- [x] Install required Jenkins plugins.
- [x] Create Jenkins pipeline job.
- [x] Configure GitHub checkout.
- [x] Configure Maven build.
- [x] Configure Docker image build.
- [x] Configure Jenkins Docker permissions.
- [x] Configure Jenkins database credentials.
- [x] Configure automatic SCM polling.
- [x] Deploy application using Jenkins.
- [x] Verify application health after deployment.

## Phase 6: Deployment and Rollback

- [x] Generate versioned Docker images.
- [x] Preserve the previous application container.
- [x] Implement deployment health checks.
- [x] Implement automatic rollback.
- [x] Test a deliberately failed deployment.
- [x] Verify restoration of the previous application version.

## Phase 7: Documentation

- [x] Create README.md.
- [x] Create project overview.
- [x] Document architecture.
- [x] Document project requirements.
- [ ] Complete remaining documentation files.
- [ ] Review and push all documentation together.

## Phase 8: Terraform

- [ ] Learn Terraform fundamentals.
- [ ] Configure Terraform project structure.
- [ ] Create reusable modules.
- [ ] Practice infrastructure provisioning locally where possible.
- [ ] Evaluate AWS resource costs before provisioning.

## Phase 9: AWS Container Services

- [ ] Understand Amazon ECR.
- [ ] Practice Docker image tagging and registry workflow.
- [ ] Understand Amazon ECS architecture.
- [ ] Learn ECS task definitions and services.
- [ ] Understand Kubernetes fundamentals.
- [ ] Learn Amazon EKS architecture.
- [ ] Evaluate AWS costs before creating resources.

## Phase 10: Monitoring

- [ ] Learn Prometheus.
- [ ] Configure Grafana dashboards.
- [ ] Monitor application health and resource usage.
- [ ] Explore application and container logs.

## Final Goal

Build a practical end-to-end DevOps project covering application development, CI/CD, Docker, deployment, rollback, Terraform, AWS container services and monitoring.
