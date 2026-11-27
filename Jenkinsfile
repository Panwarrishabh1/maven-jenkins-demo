pipeline {
    agent any

    tools {
        maven 'Maven-3'
    }

    environment {
        NEXUS_URL = 'http://localhost:8081'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn clean package'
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

        stage('Upload to Nexus') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-credentials',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    bat '''
                    curl.exe -f -u "%NEXUS_USER%:%NEXUS_PASS%" -T target/demo-app-1.0.0.jar "%NEXUS_URL%/repository/raw-artifacts/demo-app/1.0.0/demo-app-1.0.0.jar"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build, Snyk scan and Nexus upload completed!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
