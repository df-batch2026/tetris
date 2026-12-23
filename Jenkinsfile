pipeline {
    agent {
        label 'docker'
    }

    parameters {
        string(
            name: 'DOCKER_IMAGE',
            defaultValue: 'df-batch2026/tetris',
            description: 'Docker Hub image name, including namespace'
        )
    }

    environment {
        DOCKER_CREDENTIALS_ID = 'dockerhub-creds'
    }

    options {
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                    env.BUILD_IMAGE = "${params.DOCKER_IMAGE}:${env.GIT_COMMIT_SHORT}-${env.BUILD_NUMBER}"
                }
                sh 'docker build -t ${BUILD_IMAGE} -t ${DOCKER_IMAGE}:latest .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials(
                    [
                    usernamePassword(
                        credentialsId: env.DOCKER_CREDENTIALS_ID,
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    ),
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin
                        docker push ${BUILD_IMAGE}
                        docker push ${DOCKER_IMAGE}:latest
                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "Pushed ${BUILD_IMAGE} and ${DOCKER_IMAGE}:latest"
        }
        failure {
            echo 'Docker build or push failed'
        }
    }
}
