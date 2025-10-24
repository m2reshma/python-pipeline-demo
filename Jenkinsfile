pipeline {
    agent any

    environment {
        IMAGE_NAME = "python-jenkins-demo"
        CONTAINER_NAME = "python_app_container"
    }

    stages {

        stage('Checkout') {
            steps {
                echo "Cloning repository..."
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image..."
                sh 'docker build -t ${IMAGE_NAME} .'
            }
        }

        stage('Run Unit Tests') {
            steps {
                echo "Running tests inside container..."
                sh 'docker run --name ${CONTAINER_NAME}_test ${IMAGE_NAME} pytest test_app.py'
            }
        }

        stage('Run Application') {
            steps {
                echo "Running application container..."
                sh 'docker run -d --name ${CONTAINER_NAME} -p 5000:5000 ${IMAGE_NAME}'
            }
        }

        stage('Verify Running Container') {
            steps {
                echo "Checking if container is running..."
                sh 'docker ps'
            }
        }
    }

    post {
        always {
            echo "Cleaning up containers..."
            sh '''
                docker stop ${CONTAINER_NAME} || true
                docker rm ${CONTAINER_NAME} || true
                docker rm ${CONTAINER_NAME}_test || true
            '''
        }
    }
}
