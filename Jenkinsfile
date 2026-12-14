pipeline {
    agent any

    triggers {
        pollSCM('* * * * *')
    }

    environment {
        IMAGE_NAME = 'nehane/catsdogs'
        IMAGE_TAG  = "v${env.BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%IMAGE_TAG% .'
            }
        }

        stage('Test') {
            steps {
                bat 'docker run --rm %IMAGE_NAME%:%IMAGE_TAG% nginx -t'
                bat 'docker run --rm %IMAGE_NAME%:%IMAGE_TAG% grep -q "Cats vs Dogs" /usr/share/nginx/html/index.html'
            }
        }

        stage('Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    bat 'echo %DH_PASS%| docker login -u %DH_USER% --password-stdin'
                    bat 'docker push %IMAGE_NAME%:%IMAGE_TAG%'
                    bat 'docker tag %IMAGE_NAME%:%IMAGE_TAG% %IMAGE_NAME%:latest'
                    bat 'docker push %IMAGE_NAME%:latest'
                }
            }
        }

        stage('Deploy') {
            steps {
                bat 'kubectl set image deployment/catsdogs-app vote=%IMAGE_NAME%:%IMAGE_TAG%'
                bat 'kubectl rollout status deployment/catsdogs-app --timeout=120s'
            }
        }

        stage('Verify') {
            steps {
                bat 'kubectl get pods'
                bat 'kubectl get deployment catsdogs-app -o wide'
                bat 'kubectl rollout history deployment/catsdogs-app'
            }
        }
    }
}
