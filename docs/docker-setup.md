
# Docker Setup – Travel DevOps Project

## 1. Overview

Docker is used to containerize the Spring Boot application and PostgreSQL database.

The application and database run as separate containers and communicate through a custom Docker network.

## 2. Dockerfile

The application uses the following Dockerfile:

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY target/travel-app-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Explanation

- FROM: Uses Java 17 JRE as the base image.
- WORKDIR: Sets `/app` as the working directory.
- COPY: Copies the packaged Spring Boot JAR into the image.
- EXPOSE: Documents the application port.
- ENTRYPOINT: Starts the Spring Boot application.

## 3. Build the Application

```bash
./mvnw clean package -DskipTests
```

This command cleans the previous build output and packages the application.

## 4. Build the Docker Image

```bash
docker build -t travel-app:v1 .
```

Explanation:

- `docker build`: Builds a Docker image.
- `-t`: Assigns a name and tag.
- `travel-app:v1`: Image name and version.
- `.`: Uses the current directory as the build context.

## 5. PostgreSQL Container

PostgreSQL runs using the official PostgreSQL 16 image.

Container name:

`travel-postgres`

Database:

`travel_db`

Host port:

`5433`

Container port:

`5432`

A Docker volume named `travel-postgres-data` stores database data persistently.

## 6. Docker Network

Custom network:

`travel-network`

The application connects to PostgreSQL using the container name:

```text
jdbc:postgresql://travel-postgres:5432/travel_db
```

Docker provides internal DNS resolution for containers connected to the same network.

## 7. Application Container

Container name:

`travel-app`

Application port:

`8080`

The application receives database configuration through environment variables:

- `SPRING_DATASOURCE_URL`
- `SPRING_DATASOURCE_USERNAME`
- `SPRING_DATASOURCE_PASSWORD`

The database password is supplied securely by Jenkins during deployment.

## 8. Useful Docker Commands

### List running containers

```bash
docker ps
```

### List all containers

```bash
docker ps -a
```

### View application logs

```bash
docker logs travel-app
```

### View PostgreSQL logs

```bash
docker logs travel-postgres
```

### Check PostgreSQL readiness

```bash
docker exec travel-postgres pg_isready -U traveluser -d travel_db
```

### Inspect Docker network

```bash
docker network inspect travel-network
```

### Inspect Docker images

```bash
docker images
```

### Check Docker volume

```bash
docker volume inspect travel-postgres-data
```

## 9. Application Testing

Health endpoint:

```bash
curl http://localhost:8080/actuator/health
```

Retrieve users:

```bash
curl http://localhost:8080/api/users
```

Create a user:

```bash
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","email":"test@example.com"}'
```

## 10. Important Networking Difference

When the application runs directly on Ubuntu, it connects to PostgreSQL through:

`localhost:5433`

When the application runs inside Docker, it connects through:

`travel-postgres:5432`

This difference exists because `localhost` inside a container refers to that container itself, not another container.

## 11. Data Persistence

The PostgreSQL container uses the Docker volume:

`travel-postgres-data`

Stopping or removing the container does not automatically remove the volume.

Do not delete the volume unless database data is intentionally being discarded.

## 12. Current Status

- Spring Boot application container configured.
- PostgreSQL 16 container configured.
- Custom Docker network configured.
- Persistent database volume configured.
- Application-to-database connectivity verified.
- REST API and health endpoint tested.
