pipeline {
    agent any
    stages {
	stage('checkout') {
	   steps {
		git branch: "main",
 			url: 'https://github.com/nikhilsp405/travel-devops-project.git'
			}
		}
	  stage('build') {
	    steps {
		sh 'echo "JAVA_HOME=$JAVA_HOME"'
		sh 'java -version'
		sh 'javac -version'
		sh 'which javac'
		sh "chmod +x mvnw"
		sh "./mvnw clean package -DskipTests"
			}
		 }

	   }
	}
 	
	
