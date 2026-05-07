pipeline {
    agent any

    stages {

        stage('Clone Repository') {
            steps {
                git 'YOUR_GITHUB_REPOSITORY_LINK'
            }
        }

        stage('Run Unit Tests') {
            steps {
                bat 'python -m unittest test_calculator.py'
            }
        }
    }
}