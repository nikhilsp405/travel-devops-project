
# Troubleshooting – Travel DevOps Project

## 1. Overview

This document records common issues encountered while building and deploying the Travel application.

It includes symptoms, possible causes and troubleshooting commands.

## 2. Application Connection Refused

### Error

```text
curl: (7) Failed to connect to localhost port 8080: Connection refused
```

### Possible Causes

- Application container is stopped.
- Application container exited unexpectedly.
- Application failed during startup.
- Port mapping is incorrect.
- Application is not listening on port 8080.

### Troubleshooting

```bash
docker ps
docker ps -a
docker logs travel-app
docker inspect travel-app
```

Verify the application:

```bash
curl http://localhost:8080/actuator/health
```

## 3. PostgreSQL Connection Failure

### Possible Causes

- PostgreSQL container is stopped.
- Database is still starting.
- Incorrect database credentials.
- Incorrect JDBC URL.
- Application and database are not connected to the same Docker network.

### Troubleshooting

```bash
docker ps -a
docker logs travel-postgres
docker exec travel-postgres pg_isready -U traveluser -d travel_db
docker network inspect travel-network
```

### Important

From inside the application container, use:

```text
jdbc:postgresql://travel-postgres:5432/travel_db
```

From the Ubuntu host, use:

```text
jdbc:postgresql://localhost:5433/travel_db
```

## 4. Jenkins Build Failure

### Possible Causes

- Maven build failure.
- Java version mismatch.
- Missing dependencies.
- Git checkout failure.
- Docker permission problems.

### Troubleshooting

Check Java:

```bash
java -version
javac -version
```

Check Maven:

```bash
./mvnw -version
```

Check Docker access:

```bash
sudo -u jenkins docker ps
```

Review the Jenkins console output to identify the failed stage and error message.

## 5. Java Version Error

### Example

```text
release version 17 not supported
```

### Cause

The Java compiler used by Jenkins did not support the configured Java release version.

### Resolution

Install the appropriate JDK and configure Jenkins with the correct JAVA_HOME and PATH.

The application uses Java 17, while Jenkins runs using Java 21.

## 6. Jenkins Docker Permission Error

### Cause

The Jenkins service user did not initially have permission to access the Docker daemon.

### Resolution

The Jenkins user was added to the Docker group and the Jenkins service was restarted.

Verify:

```bash
id jenkins
sudo -u jenkins docker ps
```

Note: Docker group membership provides highly privileged host access.

## 7. Jenkins Credentials Error

### Example

```text
Could not find credentials entry with ID 'travel-db-password'
```

### Possible Cause

The credential ID referenced in the Jenkinsfile did not match the credential stored in Jenkins.

### Resolution

Verify the credential ID in Jenkins Credentials.

Expected ID:

```text
travel-db-password
```

Never print or commit the actual password.

## 8. Docker Container Exited

### Troubleshooting

```bash
docker ps -a
docker logs travel-app
docker inspect travel-app
```

Check the container exit code and logs.

Common causes include application startup errors, missing configuration, database connectivity failures and invalid startup commands.

## 9. Docker Network Issues

### Troubleshooting

```bash
docker network inspect travel-network
```

Verify that both the application and PostgreSQL containers are connected to the network.

## 10. Deployment Health Check Failure

### Possible Causes

- Application startup failure.
- Database connection failure.
- Incorrect application configuration.
- Port conflict.
- Application takes longer than expected to start.

### Troubleshooting

```bash
docker logs travel-app
curl -v http://localhost:8080/actuator/health
docker ps -a
```

The Jenkins pipeline waits for the health endpoint and attempts rollback if the application does not become healthy.

## 11. GitHub SCM Polling Issues

### Possible Causes

- Jenkins cannot access the repository.
- Incorrect branch configuration.
- Incorrect repository URL.
- Changes were not committed or pushed.

### Troubleshooting

```bash
git status
git log --oneline -5
git remote -v
```

Verify the Jenkins job's SCM configuration and console output.

## 12. Database Data Persistence

If the PostgreSQL container is recreated, verify that the persistent volume is still attached.

```bash
docker volume inspect travel-postgres-data
```

Avoid deleting the database volume during troubleshooting.

## 13. General Troubleshooting Approach

1. Identify the failing component.
2. Check its current status.
3. Review logs.
4. Inspect configuration.
5. Verify network connectivity.
6. Check dependencies.
7. Apply the correction.
8. Retest the application.

## 14. Current Status

The project has encountered and resolved application startup, PostgreSQL readiness, Java version, Jenkins Docker permission and Jenkins credentials issues.

The deployment rollback mechanism has also been tested.
