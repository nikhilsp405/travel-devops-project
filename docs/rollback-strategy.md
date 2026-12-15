
# Rollback Strategy – Travel DevOps Project

## 1. Overview

Rollback is used to restore the previous working application version when a new deployment fails.

The Jenkins pipeline implements a basic Docker container rollback mechanism.

## 2. Rollback Objective

- Recover from failed deployments.
- Restore the previous working application.
- Reduce manual recovery effort.
- Verify application health after deployment.

## 3. Rollback Architecture

```text
Current Application
        |
        v
Preserve Previous Container
        |
        v
Deploy New Application
        |
        v
Health Check
        |
   +----+----+
   |         |
 Success   Failure
   |         |
   v         v
Keep New   Remove Failed
Version    Container
             |
             v
         Restore Previous
             |
             v
         Start Previous
```

## 4. Rollback Process

Before deploying a new version, Jenkins:

1. Removes an older backup container if present.
2. Stops the currently running application.
3. Renames the current container to travel-app-previous.
4. Starts the new application container.
5. Checks the application health endpoint.

If the new container fails to start or the health check fails:

1. Remove the failed travel-app container.
2. Reconnect the previous container to travel-network if required.
3. Rename travel-app-previous to travel-app.
4. Start the previous application.
5. Report the deployment failure.

## 5. Example Container Versions

Example:

| Container | Image | Purpose |
|---|---|---|
| travel-app | travel-app:v12 | Previous working version |
| travel-app-previous | Older version | Backup before deployment |

During a new deployment, the previous working container is retained as a backup.

## 6. Rollback Testing

A deliberate failure was introduced to verify automatic rollback.

A test Docker image was created with an invalid application JAR entrypoint.

The Jenkins deployment was temporarily configured to use that image.

Expected result:

- New application failed to start.
- Jenkins detected deployment failure.
- Rollback function executed.
- Previous application container was restored.
- Jenkins build was marked as FAILURE.

The test confirmed that the previous application version could be restored automatically.

## 7. Important Commands

Check running containers:

```bash
docker ps
```

Check all containers:

```bash
docker ps -a
```

Check application logs:

```bash
docker logs travel-app
```

Check application health:

```bash
curl http://localhost:8080/actuator/health
```

Inspect the application image:

```bash
docker inspect travel-app
```

## 8. Limitations

- Only one previous application container is retained.
- A short application interruption occurs during deployment.
- Rollback depends on the previous image and container being available.
- The database is shared between application versions.
- Database schema changes may not be backward-compatible.
- This implementation does not provide production-grade zero-downtime recovery.

## 9. Future Improvements

- Maintain multiple known-good application versions.
- Add database migration and backward-compatibility checks.
- Introduce rolling deployments.
- Explore blue-green deployment.
- Use ECS or Kubernetes deployment strategies after cost evaluation.

## 10. Current Status

Automatic rollback was implemented in Jenkins and verified through a deliberately failed deployment.
