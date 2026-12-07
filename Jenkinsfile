pipeline {
    agent any

    stages {
        stage('1. Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com'
            }
        }
        stage('2. Build Docker Image') {
            steps {
                sh 'docker build -t my-webapp:latest .'
            }
        }
        stage('3. Deploy Container') {
            steps {
                sh 'docker stop webapp-container || true'
                sh 'docker rm webapp-container || true'
                sh 'docker run -d --name webapp-container -p 80:80 my-webapp:latest'
            }
        }
    }
}
