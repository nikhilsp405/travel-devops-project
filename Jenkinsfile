
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    options {
        disableConcurrentBuilds()
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/nikhilsp405/travel-devops-project.git'
            }
        }

        stage('Build') {
            steps {
                sh '''
                    chmod +x mvnw
                    ./mvnw clean package -DskipTests
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t travel-app:v${BUILD_NUMBER} .
                '''
            }
        }

        stage('Deploy') {
            steps {
                withCredentials([string(
                    credentialsId: 'travel-db-password',
                    variable: 'DB_PASSWORD'
                )]) {
                    sh '''
                        set -eu

                        IMAGE="travel-app:v${BUILD_NUMBER}"
                        PREVIOUS="travel-app-previous"

                        echo "Starting deployment: $IMAGE"

                        # 1. Verify Docker network
                        docker network inspect travel-network >/dev/null

                        # 2. Verify PostgreSQL is running
                        if [ "$(docker inspect -f '{{.State.Running}}' travel-postgres)" != "true" ]; then
                            echo "ERROR: PostgreSQL container is not running."
                            exit 1
                        fi

                        # 3. Verify PostgreSQL network
                        if [ "$(docker inspect -f '{{with index .NetworkSettings.Networks "travel-network"}}true{{else}}false{{end}}' travel-postgres)" != "true" ]; then
                            echo "ERROR: PostgreSQL is not connected to travel-network."
                            exit 1
                        fi

                        # 4. Check PostgreSQL readiness
                        DB_READY=0

                        for attempt in $(seq 1 30); do
                            if docker exec travel-postgres pg_isready -q -U traveluser -d travel_db; then
                                DB_READY=1
                                break
                            fi

                            echo "Waiting for PostgreSQL: $attempt"
                            sleep 5
                        done

                        if [ "$DB_READY" -ne 1 ]; then
                            echo "ERROR: PostgreSQL is not ready."
                            exit 1
                        fi

                        echo "PostgreSQL is ready."

                        # 5. Verify current application
                        if [ "$(docker inspect -f '{{.State.Running}}' travel-app)" != "true" ]; then
                            echo "ERROR: Current application is not running."
                            exit 1
                        fi

                        # 6. Rollback function
                        rollback() {
                            echo "Restoring previous application..."

                            docker rm -f travel-app 2>/dev/null || true

                            docker network connect travel-network "$PREVIOUS" 2>/dev/null || true

                            docker rename "$PREVIOUS" travel-app
                            docker start travel-app

                            echo "Previous application restored."
                        }

                        # 7. Remove older backup
                        docker rm -f "$PREVIOUS" 2>/dev/null || true

                        # 8. Preserve current application
                        docker stop travel-app
                        docker rename travel-app "$PREVIOUS"

                        # 9. Deploy new version
                        if ! docker run -d \
                            --name travel-app \
                            --network travel-network \
                            -p 8080:8080 \
                            -e SPRING_DATASOURCE_URL=jdbc:postgresql://travel-postgres:5432/travel_db \
                            -e SPRING_DATASOURCE_USERNAME=traveluser \
                            -e SPRING_DATASOURCE_PASSWORD="$DB_PASSWORD" \
                            "$IMAGE"; then

                            echo "ERROR: New container failed to start."
                            rollback
                            exit 1
                        fi

                        # 10. Application health check
                        HEALTHY=0

                        for attempt in $(seq 1 30); do
                            if curl -fsS http://localhost:8080/actuator/health \
                                | grep -Eq '"status"[[:space:]]*:[[:space:]]*"UP"'; then

                                HEALTHY=1
                                break
                            fi

                            echo "Waiting for application health: $attempt"
                            sleep 5
                        done

                        # 11. Deployment result
                        if [ "$HEALTHY" -eq 1 ]; then
                            echo "Application is healthy."
                            echo "Deployment successful."
                            echo "Previous version retained: $PREVIOUS"
                        else
                            echo "ERROR: Health check failed."
                            rollback
                            exit 1
                        fi
                    '''
                }
            }
        }
    }
}

