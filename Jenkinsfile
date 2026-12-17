
pipeline {
    agent any

    tools {
        nodejs 'NodeJS_7.8.0'
    }

    environment {
        CI = 'true'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        env.IMAGE_NAME = 'nodemain'
                        env.CONTAINER_NAME = 'node-main'
                        env.HOST_PORT = '3000'
                    } else if (env.BRANCH_NAME == 'dev') {
                        env.IMAGE_NAME = 'nodedev'
                        env.CONTAINER_NAME = 'node-dev'
                        env.HOST_PORT = '3001'
                    } else {
                        error "Unsupported branch: ${env.BRANCH_NAME}"
                    }

                    sh "docker build -t ${env.IMAGE_NAME}:v1.0 ."
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f "$CONTAINER_NAME" 2>/dev/null || true

                    docker run -d \
                        --name "$CONTAINER_NAME" \
                        -p "$HOST_PORT:3000" \
                        "$IMAGE_NAME:v1.0"
                '''
            }
        }
    }
}

