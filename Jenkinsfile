pipeline {
    agent any

    environment {
        IMAGE_NAME = "myapp:latest"
    }

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/gawalishankar/jenkins-demo-app.git'
            }
        }

        stage('Build') {
            steps {
                echo '🔧 Building Docker image...'
                sh 'docker build -t $IMAGE_NAME .'
            }
        }

        stage('Test') {
            steps {
                echo '✅ Running tests...'
                sh 'echo "No tests defined"'
            }
        }

        stage('Deploy') {
            steps {
                echo '🚀 Running Docker container...'
                sh 'docker run -d -p 8080:8080 $IMAGE_NAME'
            }
        }
    }

    post {
        success {
            echo '🎉 Pipeline completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed.'
        }
    }
}
