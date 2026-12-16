
pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '531210885636'
        ECR_REPO = 'vicky-cloud-app'
        ECR_URI = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPO}"
        APP_NAME = 'vicky-cloud-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${ECR_URI}:${BUILD_NUMBER} .'
            }
        }

        stage('Login to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region $AWS_REGION |
                    docker login --username AWS --password-stdin \
                    ${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                    docker push ${ECR_URI}:${BUILD_NUMBER}
                    docker tag ${ECR_URI}:${BUILD_NUMBER} ${ECR_URI}:latest
                    docker push ${ECR_URI}:latest
                '''
            }
        }

        stage('Deploy Application') {
            steps {
                sh '''
                    docker pull ${ECR_URI}:latest
                    docker rm -f ${APP_NAME} || true
                    docker run -d --restart unless-stopped \
                    --name ${APP_NAME} -p 8081:80 ${ECR_URI}:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'curl -f http://localhost:8081'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins CI/CD deployment completed!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
