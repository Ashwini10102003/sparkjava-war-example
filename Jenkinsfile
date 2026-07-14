pipeline {
    // Defines where the automation script will execute
    agent any 

    // Global settings for the execution flow
    environment {
       PATH = "/opt/maven/bin:PATH"            // Enables terminal colors
    }

    // Sequence of automation events
    stages {
        stage("build") {
            steps {
                sh 'mvn clean deloy'
            }
        }

        stage('SonarQube analysis') {
            environment {
                ScannerHome = tool 'Sonarqube-server'
          
            }
        }

            steps {
                withSonarQubeEnv('Sonarqube-server') {

                sh "${scannerHome}/bin/sonar-scanner"
        }
}
