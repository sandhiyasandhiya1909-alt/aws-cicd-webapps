pipeline {
    agent any

    stages {
        stage('1. Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/sandhiyasandhiya1909-alt/aws-cicd-webapps.git'
            }
        }
        stage('2. Build Docker Image') {
            steps {
                sh 'docker build -t my-webapps:latest .'
            }
        }
        stage('3. Deploy Container') {
            steps {
                sh 'docker stop webapps-container || true'
                sh 'docker rm webapps-container || true'
                sh 'docker run -d --name webapps-container -p 80:80 my-webapps:latest'
            }
        }
    }
}
