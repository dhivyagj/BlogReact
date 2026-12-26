pipeline {
    agent any

    environment {
        BACKEND_IMAGE = 'blogreact-backend'
        FRONTEND_IMAGE = 'blogreact-frontend'
    }

    stages {

        stage('Backend Tests and Lint') {
            steps {
                sh '''
                    docker run --rm --volumes-from jenkins \
                    -w "$WORKSPACE/backend" node:22-alpine \
                    sh -c "npm ci && npm test && npm run lint"
                '''
            }
        }

        stage('Frontend Production Build') {
            steps {
                sh '''
                    docker run --rm --volumes-from jenkins \
                    -w "$WORKSPACE/frontend" node:22-alpine \
                    sh -c "npm ci && npm run build"
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=blogreact \
                            -Dsonar.sources=backend/src,frontend/src \
                            -Dsonar.exclusions=**/node_modules/**,**/dist/**,**/coverage/**
                        """
                    }
                }
            }
        }

        stage('Build Docker Images') {
            steps {
                sh '''
                    docker build -t blogreact-backend:latest backend
                    docker build -t blogreact-frontend:latest frontend
                '''
            }
      
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    docker run --rm \
                    -v /var/run/docker.sock:/var/run/docker.sock \
                    aquasec/trivy:0.77.0 image --exit-code 1 --severity HIGH,CRITICAL blogreact-backend:latest

                    docker run --rm \
                    -v /var/run/docker.sock:/var/run/docker.sock \
                    aquasec/trivy:0.77.0 image --exit-code 1 --severity HIGH,CRITICAL blogreact-frontend:latest
                '''
            }
        }
    }

    post {
        always {
            echo 'BlogReact CI/CD pipeline execution completed.'
        }
    }
}
