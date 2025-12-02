pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Java project from main branch...'
            }
        }
        stage('Compile') {
            steps {
                // CHANGED: Use 'bat' for Windows
                bat 'javac HelloWorld.java'
            }
        }
        stage('Test and Run') {
            steps {
                // CHANGED: Use 'bat' for Windows
                bat 'java HelloWorld'
            }
        }
    }
    post {
        always {
            echo 'Java Pipeline finished.'
        }
    }
}
