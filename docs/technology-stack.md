
# Travel DevOps Project – Technology Stack

## 1. Application Development

| Technology | Version | Purpose |
|---|---|---|
| Java | 17 | Application development |
| Spring Boot | Project configured version | Backend framework |
| Spring Data JPA | Project dependency version | Database operations |
| Maven | Maven Wrapper version | Build automation |
| PostgreSQL | 16 | Relational database |

## 2. Version Control

| Technology | Purpose |
|---|---|
| Git | Source code version control |
| GitHub | Remote repository and collaboration |

Repository:

https://github.com/nikhilsp405/travel-devops-project

## 3. Containerization

| Technology | Purpose |
|---|---|
| Docker | Containerization |
| Dockerfile | Defines application image |
| Docker Network | Application-to-database communication |
| Docker Volume | Persistent database storage |

## 4. CI/CD

| Technology | Purpose |
|---|---|
| Jenkins | CI/CD automation |
| Jenkinsfile | Pipeline as Code |
| SCM Polling | Detect GitHub repository changes |
| Jenkins Credentials | Secure database password management |

## 5. Operating System and Runtime

| Component | Purpose |
|---|---|
| Ubuntu Linux | Local development and deployment environment |
| Java 17 JRE | Runs the Spring Boot application container |
| Java 21 JDK | Runs Jenkins and provides the required Java compiler |
| Bash | Executes pipeline shell commands |

## 6. Application Monitoring and Health

| Technology | Purpose |
|---|---|
| Spring Boot Actuator | Application health endpoint |
| Docker Logs | Container log inspection |
| Docker Inspect | Container configuration and status inspection |
| curl | API and health endpoint testing |

## 7. Planned Technologies

| Technology | Planned Purpose |
|---|---|
| Terraform | Infrastructure as Code |
| AWS ECR | Docker image registry |
| AWS ECS | Container orchestration |
| Kubernetes | Container orchestration platform |
| AWS EKS | Managed Kubernetes service |
| Prometheus | Metrics collection |
| Grafana | Monitoring dashboards |

## 8. Development Environment

- Operating System: Ubuntu Linux
- Application language: Java 17
- Build system: Maven
- Database: PostgreSQL 16
- Container runtime: Docker
- CI/CD server: Jenkins
- Source control: Git and GitHub

## 9. Architecture Approach

The project starts with a local implementation to understand the complete CI/CD workflow.

Cloud services and advanced orchestration technologies will be introduced incrementally after understanding their architecture and evaluating their costs.
