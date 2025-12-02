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
                // This command runs the Python script
                sh 'python3 hello.py'
            }
        }
    }
    post {
        always {
            echo 'Python Pipeline finished.'
        }
    }
}
