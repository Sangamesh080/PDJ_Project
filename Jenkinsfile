pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flask-app:latest .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker rm -f flask-container || true

                docker run -d \
                --name flask-container \
                -p 5000:5000 flask-app:latest
                '''
            }
        }

        stage('Test Application') {
            steps {
                sh 'curl -f http://localhost:5000/'
            }
        }
    }
}