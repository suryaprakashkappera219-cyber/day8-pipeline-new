pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Code from GitHub vachindi!'
                sh 'ls -la'
            }
        }
        stage('Build Docker Image') {
            steps {
                echo 'Docker Image Build chesthunna...'
                sh 'docker build -t surya-website .'
            }
        }
        stage('Deploy Website') {
            steps {
                echo 'Website ni Deploy chesthunna...'
                sh 'docker stop surya-website || true'
                sh 'docker rm surya-website || true'
                sh 'docker run -d --name surya-website -p 80:80 surya-website'
            }
        }
    }
    post {
        success {
            echo 'BUILD + DEPLOY SUCCESS!'
        }
        failure {
            echo 'BUILD FAILED - Console chudu'
        }
    }
}
