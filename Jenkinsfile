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
                sh 'docker build -t simple-web-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker stop web-container || true'
                sh 'docker rm web-container || true'
                sh 'docker run -d -p 4000:80 --name web-container simple-web-app'
            }
        }
    }
}