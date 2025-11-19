pipeline {
    agent any

    tools {
        maven 'Maven-3.9.8'   // configure this in Jenkins Global Tool Config
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/<your-username>/jenkins-pipeline-demo.git', branch: 'main'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean install'   // use sh 'mvn clean install' on Linux
            }
        }

        stage('Test') {
            steps {
                junit 'target/surefire-reports/*.xml'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }
}
