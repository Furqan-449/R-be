pipeline {
    agent { label 'docker' }

    environment {
        DOCKERHUB       = credentials('dockerhub-creds')
        SSH_CRED        = credentials('server-ssh-key')
        IMAGE_NAME      = 'furqan449/server-be'
        SERVER_IP       = '*.*.*.*'
        SERVER_USER     = 'ubuntu'
        ENV_FILE        = '/home/ubuntu/server.env'   // DB settings on the server (a copy of server/.env)
    }

    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    echo 'Building Backend Docker image for production...'
                    sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} -t ${IMAGE_NAME}:latest ."
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh '''
                    echo "Logging into Docker Hub..."
                    echo "${DOCKERHUB_PSW}" | docker login -u "${DOCKERHUB_USR}" --password-stdin

                    echo "Pushing backend image..."
                    docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                    docker push ${IMAGE_NAME}:latest
                '''
            }
        }

        stage('Deploy to Server') {
            steps {
                sshagent(credentials: ['server-ssh-key']) {
                    sh """
                        echo "Connecting to Remote Server..."
                        ssh -o StrictHostKeyChecking=no ${SERVER_USER}@${SERVER_IP} '
                            set -e

                            test -f ${ENV_FILE} || (echo "Missing ${ENV_FILE} on the server"; exit 1)

                            echo "Pulling backend image ${BUILD_NUMBER}..."
                            docker pull ${IMAGE_NAME}:${BUILD_NUMBER}

                            echo "Stopping existing backend container..."
                            docker stop server || true
                            docker rm server || true
                            docker rm -f server-be || true   # old container name; delete this line after the first deploy

                            echo "Running new backend container on dokploy-network..."
                            docker run -d \\
                              --name server \\
                              --restart unless-stopped \\
                              --network dokploy-network \\
                              --env-file ${ENV_FILE} \\
                              ${IMAGE_NAME}:${BUILD_NUMBER}

                            echo "Checking the container stays up..."
                            sleep 5
                            docker inspect -f "{{.State.Running}} {{.RestartCount}}" server | grep -qx "true 0" || (docker logs --tail 50 server; exit 1)

                            echo "Cleaning old images on server..."
                            docker images ${IMAGE_NAME} --format "{{.Repository}}:{{.Tag}}" | grep -v ":${BUILD_NUMBER}\$" | xargs -r docker rmi || true
                            docker image prune -f
                        '
                    """
                }
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
            sh "docker rmi ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest || true"
        }
        success {
            echo 'Backend Jenkins Pipeline successful! Backend app live server par deploy ho chuki hai.'
        }
        failure {
            echo 'Backend Pipeline fail ho gayi! Logs check karein.'
        }
    }
}
