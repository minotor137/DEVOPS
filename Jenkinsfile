pipeline {
    agent any

    tools {
        maven 'M3'
    }

    stages {
        stage('Build') {
            steps {
                bat 'java -version'
                bat 'mvn clean test package'
                bat 'java -jar target/my-app-1.0-SNAPSHOT.jar'
            }
        }
    }
}
