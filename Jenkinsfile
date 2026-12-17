pipeline {
    agent any

    environment {
        IMAGE_NAME       = 'my-devops-app'
        IMAGE_TAG        = 'latest'
        IMAGE_TAR        = 'app-image.tar.gz'
        DOCKER_HOST_IP   = '3.25.63.183'
        DOCKER_HOST_USER = 'ubuntu'
        CONTAINER_NAME   = 'my-devops-app'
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
                    script {
                        def scannerHome = tool 'SonarScanner'
                        def token = env.SONAR_AUTH_TOKEN ?: env.SONAR_TOKEN ?: ''
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                              -Dsonar.projectKey=my-devops-app \
                              -Dsonar.sources=. \
                              -Dsonar.login="${token}" \
                              -Dsonar.token="${token}"
                        """
                    }
                }
            }
        }

        stage('Build & Deploy to Docker Server') {
            steps {
                sh """
                    docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                    docker save ${IMAGE_NAME}:${IMAGE_TAG} | gzip > ${IMAGE_TAR}
                """

                sshagent(credentials: ['docker-server-key']) {
                    sh """
                        scp -o StrictHostKeyChecking=no ${IMAGE_TAR} ${DOCKER_HOST_USER}@${DOCKER_HOST_IP}:/home/${DOCKER_HOST_USER}/${IMAGE_TAR}
                        ssh -o StrictHostKeyChecking=no ${DOCKER_HOST_USER}@${DOCKER_HOST_IP} '
                            gunzip -c /home/${DOCKER_HOST_USER}/${IMAGE_TAR} | docker load &&
                            docker rm -f ${CONTAINER_NAME} || true &&
                            docker run -d --name ${CONTAINER_NAME} --restart unless-stopped -p 80:80 ${IMAGE_NAME}:${IMAGE_TAG} &&
                            rm -f /home/${DOCKER_HOST_USER}/${IMAGE_TAR}
                        '
                    """
                }
            }
        }
    }

    post {
        always {
            sh "rm -f ${IMAGE_TAR}"
        }
    }
}
