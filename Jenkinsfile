
pipeline {
    agent any
    triggers {
    pollSCM('H/2 * * * *')
	    }
    stages {
        stage('checkout') {
            steps {
                git branch: "main",
                    url: 'https://github.com/nikhilsp405/travel-devops-project.git'
            }
        }

        stage('build') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw clean package -DskipTests'
            }
        }

        stage('docker-build') {
            steps {
                sh 'docker build -t travel-app:v2 .'
            }
        }

        stage('deploy') {
            steps {
                withCredentials([string(
                    credentialsId: 'travel-db-password',
                    variable: 'DB_PASSWORD'
                )]) {
                    sh '''
                        docker rm -f travel-app || true

                        docker run -d \
                            --name travel-app \
                            --network travel-network \
                            -p 8080:8080 \
                            -e SPRING_DATASOURCE_URL=jdbc:postgresql://travel-postgres:5432/travel_db \
                            -e SPRING_DATASOURCE_USERNAME=traveluser \
                            -e SPRING_DATASOURCE_PASSWORD="$DB_PASSWORD" \
                            travel-app:v2
                    '''
                }
            }
        }
    }
}

