pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh '''
                python3 -m venv venv
                . venv/bin/activate
                pip install -r requirements.txt
                pytest
                '''
            }
        }

        stage('Build Docker image') {
            steps {
                sh 'docker build -t demo-api-devops:${BUILD_NUMBER} .'
            }
        }

        stage('Docker API call') {
            steps {
                sh '''
                curl -s --unix-socket /var/run/docker.sock \
                  http://localhost/images/json | head -c 500
                '''
            }
        }
    }

    post {
        success { echo 'Pipeline réussi' }
        failure { echo 'Pipeline en échec' }
    }
}
