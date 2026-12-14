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
		sh "./mvnw clean package -DskipTests"
			}
		 }
	 stage ('docker-build'){
	    steps {
	        sh "docker build -t travel-app:v2 . "
			}
		}
	   }
	}
 	
	
