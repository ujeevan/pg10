
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        DOCKER = "C:/Users/Jeevan/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                bat '"C:/Users/Jeevan/AppData/Local/Python/bin/python.exe" app.py'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"%DOCKER%" build -t localhost:5000/abh-app:%BUILD_NUMBER% .'
            }
        }

        stage('Push Image') {
            steps {
                bat '"%DOCKER%" push localhost:5000/abh-app:%BUILD_NUMBER%'
            }
        }
    }
}
