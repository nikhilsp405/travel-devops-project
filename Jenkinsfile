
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

                        echo "Preparing deployment of $IMAGE"

                        # Ensure the current application exists
                        docker inspect travel-app >/dev/null

                        # Remove an older backup, if present
                        docker rm -f "$PREVIOUS" 2>/dev/null || true

                        # Preserve the currently running version
                        docker stop travel-app
                        docker rename travel-app "$PREVIOUS"

                        # Start the new version
                        if ! docker run -d \
                            --name travel-app \
                            --network travel-network \
                            -p 8080:8080 \
                            -e SPRING_DATASOURCE_URL=jdbc:postgresql://travel-postgres:5432/travel_db \
                            -e SPRING_DATASOURCE_USERNAME=traveluser \
                            -e SPRING_DATASOURCE_PASSWORD="$DB_PASSWORD" \
                            "$IMAGE"; then

                            echo "Deployment failed. Restoring previous version."

                            docker rm -f travel-app 2>/dev/null || true
                            docker rename "$PREVIOUS" travel-app
                            docker start travel-app

                            exit 1
                        fi

                        # Health check: maximum 150 seconds
                        HEALTHY=0

                        for attempt in $(seq 1 30); do

                            if curl -fsS \
                                http://localhost:8080/actuator/health \
                                | grep -Eq '"status"[[:space:]]*:[[:space:]]*"UP"'; then

                                HEALTHY=1
                                break
                            fi

                            echo "Waiting for application health: $attempt"
                            sleep 5
                        done

                        # Deployment result
                        if [ "$HEALTHY" -eq 1 ]; then

                            echo "Application is healthy."
                            echo "Deployment successful."

                            echo "Previous version retained for rollback: $PREVIOUS"

                        else

                            echo "Health check failed."
                            echo "Restoring previous version."

                            docker rm -f travel-app 2>/dev/null || true
                            docker rename "$PREVIOUS" travel-app
                            docker start travel-app

                            exit 1
                        fi
                    '''
                }
            }
        }
    }
}

