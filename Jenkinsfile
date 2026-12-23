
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
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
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
                --exit-code 0 \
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

        stage('Deploy Container') {
            steps {
                sh '''
                    if docker container inspect "$CONTAINER_NAME" >/dev/null 2>&1; then
                        docker rm -f "$CONTAINER_NAME"
                    fi

                    docker run -d \
                        --name "$CONTAINER_NAME" \
                        -p 3000:3000 \
                        -e HOST=0.0.0.0 \
                        -e BROWSER=none \
                        "$IMAGE_NAME:$IMAGE_TAG"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    for i in $(seq 1 60); do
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
            echo 'Deployment successful!'
        }

        failure {
            echo 'Deployment failed!'
        }
    }
}
