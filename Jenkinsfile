
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        skipDefaultCheckout()
    }

    environment {
        IMAGE_NAME = 'zomato'
        IMAGE_TAG = "build-${BUILD_NUMBER}"
        CONTAINER_NAME = 'zomato-container'

        AWS_REGION = 'ap-south-1'
        ECR_REPO_NAME = 'foodapp-zomato'
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Production Image') {
            steps {
                sh '''
                    docker build --pull \
                        -f Dockerfile.prod \
                        -t "$IMAGE_NAME:$IMAGE_TAG" .
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    trivy image \
                        --cache-dir /var/lib/jenkins/trivy-cache \
                        --parallel 1 \
                        --scanners vuln \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        --format table \
                        --output trivy-report.txt \
                        "$IMAGE_NAME:$IMAGE_TAG"
                '''
            }

            post {
                always {
                    archiveArtifacts artifacts: 'trivy-report.txt',
                                     allowEmptyArchive: true
                }
            }
        }

        stage('AWS ECR Authentication') {
            steps {
                script {
                    env.AWS_ACCOUNT_ID = sh(
                        script: 'aws sts get-caller-identity --query Account --output text',
                        returnStdout: true
                    ).trim()

                    env.ECR_REGISTRY = "${env.AWS_ACCOUNT_ID}.dkr.ecr.${env.AWS_REGION}.amazonaws.com"

                    env.ECR_IMAGE = "${env.ECR_REGISTRY}/${env.ECR_REPO_NAME}:${env.IMAGE_TAG}"
                }

                sh '''
                    aws ecr get-login-password \
                        --region "$AWS_REGION" |
                    docker login \
                        --username AWS \
                        --password-stdin "$ECR_REGISTRY"
                '''
            }
        }

        stage('Tag and Push to ECR') {
            steps {
                sh '''
                    docker tag "$IMAGE_NAME:$IMAGE_TAG" "$ECR_IMAGE"

                    docker push "$ECR_IMAGE"
                '''
            }
        }

        stage('Pull Image from ECR') {
            steps {
                sh '''
                    docker pull "$ECR_IMAGE"
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    if docker container inspect "$CONTAINER_NAME" >/dev/null 2>&1; then
                        docker rm -f "$CONTAINER_NAME"
                    fi

                    docker run -d \
                        --name "$CONTAINER_NAME" \
                        --restart unless-stopped \
                        -p 3000:80 \
                        "$ECR_IMAGE"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    for i in $(seq 1 30); do
                        if curl -fsS http://localhost:3000/ > /dev/null; then
                            echo "Application is running successfully"
                            exit 0
                        fi

                        sleep 5
                    done

                    docker logs "$CONTAINER_NAME"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'ECR production deployment successful!'
        }

        failure {
            echo 'Pipeline failed! Check console output.'
        }

        always {
            sh '''
                if [ -n "${ECR_REGISTRY:-}" ]; then
                    docker logout "$ECR_REGISTRY"
                fi
            '''
        }
    }
}
