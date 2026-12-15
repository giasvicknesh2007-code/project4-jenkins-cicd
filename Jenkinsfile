
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'GitHub source code checkout stage'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment stage ready'
            }
        }
    }

    post {
        success {
            echo 'GitHub Jenkins CI/CD SUCCESS!'
        }
    }
}
