
pipeline {
    agent any

    tools {
        maven 'Maven'
        jdk 'JDK17'
    }

    environment {
        NEXUS_URL = 'http://localhost:8081'
        NEXUS_RAW_REPO = 'raw-artifacts'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Panwarrishabh1/maven-jenkins-demo.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package'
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
                    curl.exe -f -u "%NEXUS_USER%:%NEXUS_PASS%" -T target/demo-app-1.0.0.jar "%NEXUS_URL%/repository/%NEXUS_RAW_REPO%/demo-app/1.0.0/demo-app-1.0.0.jar"
                    '''
                }
            }
        }

        stage('Maven Deploy') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-credentials',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    bat '''
                    mvn -B -DskipTests deploy ^
                    -Dnexus.username="%NEXUS_USER%" ^
                    -Dnexus.password="%NEXUS_PASS%"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build and Nexus deployment successful!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
