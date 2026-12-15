
# AWS ECR, ECS and EKS – Implementation Plan

## 1. Objective

Extend the existing Travel DevOps project to understand AWS container services and cloud-native deployment.

The implementation will be incremental, starting with image management and progressing toward container orchestration.

## 2. Current Architecture

The application currently runs locally using:

- Java 17 and Spring Boot
- PostgreSQL 16
- Docker
- Jenkins
- GitHub

Jenkins builds a Docker image and deploys it to the local Docker environment.

## 3. Amazon ECR

Amazon Elastic Container Registry (ECR) is a managed container image registry.

### Purpose

ECR stores Docker images so deployment platforms can retrieve them.

### Planned Workflow

1. Build the Spring Boot application.
2. Build a Docker image.
3. Create an ECR repository after reviewing costs.
4. Authenticate Docker with ECR.
5. Tag the local image with the ECR repository URI.
6. Push the image to ECR.
7. Verify the image in the registry.

### Example Image Flow

```text
Spring Boot Source Code
        |
        v
   Jenkins Build
        |
        v
   Docker Image
        |
        v
     AWS ECR
```

## 4. Amazon ECS

Amazon Elastic Container Service (ECS) is a managed container orchestration service.

### Important Components

- Cluster: Logical grouping for running workloads.
- Task Definition: Describes containers, images, ports, CPU, memory and configuration.
- Task: A running instance of a task definition.
- Service: Maintains the desired number of running tasks.
- Launch Type: Determines the compute environment, such as EC2 or Fargate.

### Planned Workflow

1. Understand ECS architecture.
2. Learn task definitions.
3. Learn ECS services.
4. Understand networking and security groups.
5. Understand deployment and scaling.
6. Evaluate costs before creating cloud resources.

### Example Architecture

```text
             AWS ECR
                |
                v
           ECS Service
                |
                v
            ECS Tasks
                |
                v
        Spring Boot Container
```

## 5. Kubernetes Fundamentals

Before learning EKS, understand Kubernetes locally.

### Topics

- Cluster architecture
- Control plane and worker nodes
- Pods
- Deployments
- Services
- ConfigMaps
- Secrets
- Namespaces
- Persistent Volumes
- Resource requests and limits
- Horizontal Pod Autoscaling
- Rolling updates
- Rollbacks
- Troubleshooting

### Local Practice

Use a local Kubernetes environment such as Minikube or Kind where practical.

The goal is to deploy the existing Travel application without creating an AWS cluster.

## 6. Amazon EKS

Amazon Elastic Kubernetes Service (EKS) is AWS's managed Kubernetes service.

### Important Components

- EKS Cluster
- Kubernetes Control Plane
- Worker Nodes
- Managed Node Groups
- Pods
- Deployments
- Services
- AWS IAM integration
- Networking

### Planned Architecture

```text
              GitHub
                 |
                 v
               Jenkins
                 |
                 v
              Docker
                 |
                 v
               ECR
                 |
                 v
                EKS
                 |
                 v
          Kubernetes Deployment
                 |
                 v
           Travel Application
```

## 7. Jenkins Integration

The future pipeline will be extended to:

1. Checkout source code.
2. Build the application using Maven.
3. Build a Docker image.
4. Push the image to ECR.
5. Deploy the image using ECS or Kubernetes.
6. Verify application health.

The ECS and EKS deployment workflows will be studied separately.

## 8. Security Considerations

- Use IAM roles and least-privilege permissions.
- Avoid storing AWS access keys in source code.
- Use secure handling for application secrets.
- Restrict access to container images and cloud resources.
- Review network exposure and security groups.

## 9. Cost Management

AWS resources may generate charges.

Important considerations:

- ECR storage and data transfer may incur charges.
- ECS compute resources may incur charges.
- Fargate usage is billed based on allocated resources and duration.
- EKS has a cluster management charge, and worker compute resources may cost extra.

No AWS resources will be created until pricing, free-tier eligibility and the account's billing implications have been reviewed.

## 10. Implementation Sequence

1. Understand ECR and image registries.
2. Practice Docker image tagging locally.
3. Review ECR pricing and authentication.
4. Learn ECS architecture.
5. Learn Kubernetes locally.
6. Practice Kubernetes deployments.
7. Understand EKS architecture.
8. Evaluate costs before any AWS deployment.

## 11. Current Status

ECR, ECS, Kubernetes and EKS are planned learning and implementation activities.

The existing application is currently deployed locally using Docker and Jenkins.
