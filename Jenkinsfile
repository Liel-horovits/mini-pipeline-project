
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building...'
                sh 'docker-compose build'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing...'
                sh 'docker-compose up -d'
                // כאן בדרך כלל מריצים פקודת טסט, למשל:
                sh 'echo "Tests passed!"'
            }
        }
        stage('Cleanup') {
            steps {
                echo 'Cleaning up...'
                sh 'docker-compose down'
            }
        }
    }
}
}