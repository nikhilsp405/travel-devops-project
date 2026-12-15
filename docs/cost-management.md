
# AWS Cost Management – Travel DevOps Project

## 1. Objective

The project follows a cost-conscious approach.

The primary objective is to learn AWS DevOps services while avoiding unexpected AWS charges.

No AWS resources should be created without reviewing their pricing and billing implications first.

## 2. Current Environment

The current project runs locally on Ubuntu Linux.

| Component | Environment |
|---|---|
| Application | Local Docker |
| Database | Local PostgreSQL Docker container |
| CI/CD | Local Jenkins |
| Source Code | GitHub |
| Containerization | Local Docker |
| Monitoring | Planned |

The current implementation does not require AWS compute resources.

## 3. AWS Services Under Consideration

| AWS Service | Purpose | Cost Consideration |
|---|---|---|
| Amazon ECR | Store Docker images | Storage and data transfer may incur charges |
| Amazon ECS | Run containers | Compute resources may incur charges |
| AWS Fargate | Serverless container compute | Billed based on allocated resources and duration |
| Amazon EC2 | Virtual machines | Instance, storage and data transfer charges may apply |
| Amazon EKS | Managed Kubernetes | Cluster management and compute charges apply |
| Amazon S3 | Object storage | Storage, requests and data transfer may incur charges |
| Amazon CloudWatch | Monitoring and logs | Usage-based charges may apply |
| AWS NAT Gateway | Private subnet internet access | Hourly and data processing charges apply |
| Amazon RDS | Managed database | Database instance, storage and backup charges may apply |
| Elastic Load Balancing | Distribute traffic | Load balancer and usage charges may apply |

## 4. Cost-Saving Rules

- Prefer local development and testing.
- Do not create unnecessary AWS resources.
- Review pricing before creating any resource.
- Check free-tier eligibility and applicable usage limits.
- Avoid leaving test infrastructure running.
- Monitor AWS billing and usage.
- Delete temporary resources after testing when safe.
- Preserve important application and database data.
- Never assume a service is free just because an AWS Free Plan or free-tier offer exists.

## 5. ECR, ECS and EKS Considerations

### ECR

Learn image tagging, authentication and registry workflows locally first.

Review storage and data transfer charges before pushing images to AWS.

### ECS

Understand clusters, task definitions and services before creating an ECS deployment.

Evaluate the compute cost of EC2 and Fargate options.

### EKS

Learn Kubernetes using Minikube or Kind locally.

Do not create an EKS cluster until the cluster management charge and worker-node costs are understood.

## 6. AWS Billing Checks

Before deploying resources:

1. Review AWS Free Plan or free-tier eligibility.
2. Check the current pricing page for each service.
3. Estimate expected usage.
4. Review storage and data transfer costs.
5. Configure billing alerts where available.
6. Check the AWS billing dashboard regularly.
7. Confirm the resources are removed after testing.

Billing alerts help with monitoring but do not guarantee that charges will be prevented.

## 7. Important Restrictions

The project must not create the following resources without a separate cost review:

- EKS clusters.
- NAT Gateways.
- RDS databases.
- Application or Network Load Balancers.
- Long-running EC2 instances.
- Paid monitoring or logging services.

## 8. Current Status

The project is currently implemented locally.

AWS deployment remains planned and will proceed only after reviewing costs, account eligibility and user approval.

## 9. Final Goal

Build practical AWS DevOps knowledge while maintaining control over cloud spending and avoiding unnecessary charges.
