pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                  url:'https://github.com/Lavannyaa/Addnum.git'
            }
        }

        stage('Compile') {
            steps {
                bat 'javac Addnum.java'
            }
        }

        stage('Execute') {
            steps {
                bat 'java Addnum'
            }
        }
    }
    post {
        success{
                echo 'Program Executed Successfully'
            }
        failure{
                echo 'Program Execution Failed'
            }
        always{
                echo 'Pipeline Completed'
              }
        }
    }