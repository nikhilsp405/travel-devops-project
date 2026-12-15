
# Travel DevOps Project – Overview

## 1. Introduction

The Travel DevOps Project is an end-to-end DevOps implementation for a Java Spring Boot application.

The objective is to automate application build, containerization, deployment, health verification and rollback using Jenkins, Docker and GitHub.

## 2. Business Objective

Build a reliable application delivery workflow that reduces manual deployment effort and improves deployment consistency.

## 3. Application Architecture

- Backend: Java 17 and Spring Boot
- Database: PostgreSQL 16
- Build tool: Maven
- Containerization: Docker
- CI/CD: Jenkins
- Source control: Git and GitHub
- Operating system: Ubuntu Linux

## 4. Application Features

- Retrieve users through REST API.
- Create users through REST API.
- Store user information in PostgreSQL.
- Expose application health status using Spring Boot Actuator.

## 5. CI/CD Workflow

1. Developer pushes changes to GitHub.
2. Jenkins detects changes using SCM polling.
3. Jenkins checks out source code.
4. Maven builds the application.
5. Docker creates a versioned image.
6. Jenkins verifies PostgreSQL readiness.
7. Jenkins deploys the new container.
8. Jenkins checks application health.
9. If deployment fails, Jenkins attempts rollback.

## 6. Deployment Environment

The application and database currently run in Docker containers on a local Ubuntu machine.

The containers communicate using a custom Docker network called `travel-network`.

PostgreSQL data is persisted using `travel-postgres-data`.

## 7. Project Learning Objectives

- Understand practical CI/CD implementation.
- Automate Docker image creation and deployment.
- Implement deployment health checks.
- Understand rollback and recovery.
- Learn Terraform and AWS infrastructure automation.
- Explore ECR, ECS, Kubernetes and EKS.
- Implement monitoring using Prometheus and Grafana.

## 8. Current Status

Local application, database integration, Docker deployment, Jenkins CI/CD and rollback testing have been implemented.

AWS deployment, Terraform automation, Kubernetes and monitoring remain planned activities.
