pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/AhmedElbassuony/cloud-computing-task-4.git'
            }
        }

        stage('Run Unit Tests') {
            steps {
                bat 'python -m unittest test_calculator.py'
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}