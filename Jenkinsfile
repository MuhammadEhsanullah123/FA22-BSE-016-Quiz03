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
                // This command compiles the Java file
                sh 'javac HelloWorld.java'
            }
        }
        stage('Test and Run') {
            steps {
                // This command runs the compiled Java class
                sh 'java HelloWorld'
            }
        }
    }
    post {
        always {
            echo 'Java Pipeline finished.'
        }
    }
}