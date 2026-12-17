pipeline {
    agent any

    environment {
        SONAR_PROJECT_KEY = 'my-devops-app'
        DOCKER_SERVER_IP  = '3.25.63.183'
        IMAGE_NAME        = 'my-devops-app:latest'
        APP_PORT          = '80'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh """
                        ${tool 'SonarScanner'}/bin/sonar-scanner \
                          -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                          -Dsonar.sources=.
                    """
                }
            }
        }

        stage('Build & Deploy to Docker Server') {
            steps {
                sh "docker build -t ${IMAGE_NAME} ."
                sh "docker save ${IMAGE_NAME} | gzip > app-image.tar.gz"

                sshagent(credentials: ['docker-server-key']) {
                    sh """
                        scp -o StrictHostKeyChecking=no app-image.tar.gz ubuntu@${DOCKER_SERVER_IP}:/home/ubuntu/
                        ssh -o StrictHostKeyChecking=no ubuntu@${DOCKER_SERVER_IP} '
                            gunzip -f /home/ubuntu/app-image.tar.gz &&
                            docker load -i /home/ubuntu/app-image.tar &&
                            rm -f /home/ubuntu/app-image.tar &&
                            docker rm -f my-devops-app || true &&
                            docker run -d --name my-devops-app --restart unless-stopped -p ${APP_PORT}:80 ${IMAGE_NAME}
                        '
                    """
                }
            }
        }
    }

    post {
        always {
            sh "rm -f app-image.tar.gz || true"
        }
    }
}
