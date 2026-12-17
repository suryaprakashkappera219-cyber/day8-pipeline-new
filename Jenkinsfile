pipeline {
    agent any
    environment {
        DOCKER_IMAGE = 'suryaprakashkappera/surya-website'
    }
    stages {
        stage('Checkout') {
            steps {
                echo 'Code vachindi!'
                sh 'ls -la'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing...'
                sh 'test -f index.html && echo "index.html dorikindi - TEST PASS!"'
            }
        }
        stage('Build Docker Image') {
            steps {
                echo 'Image Build chesthunna...'
                sh 'docker build -t $DOCKER_IMAGE:latest .'
            }
        }
        stage('Push to DockerHub') {
            steps {
                echo 'DockerHub ki Push chesthunna...'
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push $DOCKER_IMAGE:latest'
                }
            }
        }
        stage('Deploy Website') {
            steps {
                echo 'Deploy chesthunna...'
                sh 'docker stop surya-website || true'
                sh 'docker rm surya-website || true'
                sh 'docker run -d --name surya-website -p 80:80 $DOCKER_IMAGE:latest'
            }
        }
    }
    post {
        success { echo 'DAY 14 SUCCESS! TEST + BUILD + PUSH + DEPLOY DONE!' }
        failure { echo 'FAILED - Console chudu' }
    }
}
