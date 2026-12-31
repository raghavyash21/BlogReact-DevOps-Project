pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '401442497650'
        ECR_REGISTRY = '401442497650.dkr.ecr.ap-south-1.amazonaws.com'
        BACKEND_IMAGE = 'blog-backend'
        FRONTEND_IMAGE = 'blog-frontend'
        K8S_NAMESPACE = 'blog-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'echo "Building commit: $(git rev-parse --short HEAD)"'
            }
        }

        stage('Backend Lint and Test') {
            steps {
                sh '''
                    docker run --rm \
                      -v "$WORKSPACE/backend:/app" -w /app \
                      node:22-bookworm-slim sh -c \
                      "npm ci && npm run lint && npm test"
                '''
            }
        }

        stage('Frontend Lint and Build') {
            steps {
                sh '''
                    docker run --rm \
                      -v "$WORKSPACE/frontend:/app" -w /app \
                      node:22-bookworm-slim sh -c \
                      "npm ci && npm run lint && npm run build"
                '''
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    docker build -t ${BACKEND_IMAGE}:${BUILD_NUMBER} ./backend
                    docker build -t ${FRONTEND_IMAGE}:${BUILD_NUMBER} ./frontend
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    trivy image --severity CRITICAL --exit-code 1 \
                      ${BACKEND_IMAGE}:${BUILD_NUMBER}
                    trivy image --severity CRITICAL --exit-code 1 \
                      ${FRONTEND_IMAGE}:${BUILD_NUMBER}

                    trivy image --severity HIGH \
                      ${BACKEND_IMAGE}:${BUILD_NUMBER}
                    trivy image --severity HIGH \
                      ${FRONTEND_IMAGE}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Push Images to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region ${AWS_REGION} |
                      docker login --username AWS --password-stdin ${ECR_REGISTRY}

                    docker tag ${BACKEND_IMAGE}:${BUILD_NUMBER} \
                      ${ECR_REGISTRY}/${BACKEND_IMAGE}:${BUILD_NUMBER}
                    docker tag ${FRONTEND_IMAGE}:${BUILD_NUMBER} \
                      ${ECR_REGISTRY}/${FRONTEND_IMAGE}:${BUILD_NUMBER}

                    docker push ${ECR_REGISTRY}/${BACKEND_IMAGE}:${BUILD_NUMBER}
                    docker push ${ECR_REGISTRY}/${FRONTEND_IMAGE}:${BUILD_NUMBER}
                '''
            }
        }

        stage('Deploy to Amazon EKS') {
            steps {
                sh '''
                    kubectl set image deployment/blog-backend \
                      blog-backend=${ECR_REGISTRY}/${BACKEND_IMAGE}:${BUILD_NUMBER} \
                      -n ${K8S_NAMESPACE}

                    kubectl set image deployment/blog-frontend \
                      blog-frontend=${ECR_REGISTRY}/${FRONTEND_IMAGE}:${BUILD_NUMBER} \
                      -n ${K8S_NAMESPACE}

                    kubectl rollout status deployment/blog-backend \
                      -n ${K8S_NAMESPACE} --timeout=180s

                    kubectl rollout status deployment/blog-frontend \
                      -n ${K8S_NAMESPACE} --timeout=180s

                    kubectl get pods -n ${K8S_NAMESPACE}
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the failed stage before deploying.'
        }
        always {
            sh 'docker image prune -f || true'
        }
    }
}
