
pipeline {
    agent any

    tools {
        maven 'Maven-3'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn clean verify'
            }
        }

        stage('Snyk Dependency Scan') {
            steps {
                snykSecurity(
                    snykInstallation: 'Snyk-CLI',
                    snykTokenId: 'snyk-api-token',
                    failOnIssues: false,
                    severity: 'high',
                    additionalArguments: '--file=pom.xml'
                )
            }
        }
    }

    post {
        always {
            echo 'Review Jenkins console and Snyk scan findings.'
        }
        success {
            echo 'Build and configured security gate passed.'
        }
        failure {
            echo 'Build, test, or security gate failed.'
        }
    }
}
