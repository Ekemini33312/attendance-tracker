pipeline {
    agent any

    environment {
        // Docker Hub credentials (ID must match the one stored in Jenkins)
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')

        // Docker Hub repository
        IMAGE_NAME = 'ekemini33312/attendance-tracker'
    
    }
     triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Ekemini33312/attendance-tracker.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} ."
                sh "docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest"
            }
        }

        stage('Trivy Scan') {
            steps {
                // Fail the pipeline on CRITICAL vulnerabilities
                sh """
                    trivy image \
                        --exit-code 1 \
                        --severity CRITICAL \
                        --format table \
                        ${IMAGE_NAME}:${BUILD_NUMBER}
                """
            }
        }

        stage('Push to Docker Hub') {
            steps {
                // Login using the bound credentials (safer than exposing password)
                sh '''
                    echo "$DOCKERHUB_CREDENTIALS_PSW" | docker login \
                        -u "$DOCKERHUB_CREDENTIALS_USR" \
                        --password-stdin
                '''

                sh "docker push ${IMAGE_NAME}:${BUILD_NUMBER}"
                sh "docker push ${IMAGE_NAME}:latest"
            }
        }
    }

    post {
        always {
            // Always log out, even if the pipeline fails
            sh 'docker logout || true'
        }

        success {
            echo "Image ${IMAGE_NAME}:${BUILD_NUMBER} pushed successfully"
        }

        failure {
            echo "Pipeline failed"
        }
    }
}
