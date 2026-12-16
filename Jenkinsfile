pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t simple-cicd-pipeline:latest .'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker rm -f simple-cicd-app || true
                    docker run -d \
                    --name simple-cicd-app \
                    -p 8085:80 \
                    simple-cicd-pipeline:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Jenkins logs.'
        }
    }
}