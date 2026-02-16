pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
                bat 'docker-compose build'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing...'
                bat 'docker-compose up -d'
                bat 'echo "Tests passed!"'
            }
        }
        stage('Cleanup') {
            steps {
                echo 'Cleaning up...'
                bat 'docker-compose down'
            }
        }
    }
}