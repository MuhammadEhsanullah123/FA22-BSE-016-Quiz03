pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Python project from python-branch...'
            }
        }
        stage('Run Python Script') {
            steps {
                // CHANGED: Use 'bat' for Windows and 'python' instead of 'python3'
                bat 'python hello.py'
            }
        }
    }
    post {
        always {
            echo 'Python Pipeline finished.'
        }
    }
}
