pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 20, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    triggers {
        githubPush()
    }

    environment {
        DOCKERHUB_REPO = 'fireadithya/taskflow-cicd'
        APP_VERSION    = '1.0.0'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install & Test') {
            steps {
                bat 'npm install'
                bat 'npm test'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat """
                    docker build ^
                      --build-arg APP_VERSION="${APP_VERSION}" ^
                      --build-arg BUILD_NUMBER="${BUILD_NUMBER}" ^
                      -t "${DOCKERHUB_REPO}:${BUILD_NUMBER}" ^
                      -t "${DOCKERHUB_REPO}:latest" ^
                      .
                """
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: '34ed8fa3-cf13-4e1f-913d-b4f7dda21fd9',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    bat 'echo %DOCKERHUB_TOKEN% | docker login -u %DOCKERHUB_USER% --password-stdin'
                    bat "docker push ${DOCKERHUB_REPO}:${BUILD_NUMBER}"
                    bat "docker push ${DOCKERHUB_REPO}:latest"
                }
            }
        }
    }

    post {
        success {
            script {
                notifySlack('SUCCESS', 'good')
            }
        }
        failure {
            script {
                notifySlack('FAILED', 'danger')
            }
        }
        cleanup {
            bat 'docker logout || exit /b 0'
            bat "docker rmi ${DOCKERHUB_REPO}:${BUILD_NUMBER} ${DOCKERHUB_REPO}:latest || exit /b 0"
            deleteDir()
        }
    }
}

def notifySlack(String status, String color) {
    def duration = currentBuild.durationString.replace(' and counting', '')
    def msg = "TaskFlow CI ${status}: ${env.JOB_NAME} #${env.BUILD_NUMBER} (${duration}) | Image: ${env.DOCKERHUB_REPO}:${env.BUILD_NUMBER} | ${env.BUILD_URL}"
    slackSend(color: color, message: msg)
}
