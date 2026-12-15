pipeline {
    agent any

    tools { nodejs 'node22' }   // name of your NodeJS installation

    triggers {
        // githubPush()              // GitHub webhook
        pollSCM('H/10 * * * *')   // fallback: poll every 10 minutes
    }

    environment {
        APP_DIR    = 'tetris'
        BUILD_DIR  = 'dist'               // 'build' for CRA
        DEPLOY_DIR = '/var/www/tetris'
    }

    options {
        //timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout'){
            steps{
                checkout scmGit(branches: [[name: '*/main']], extensions: [], userRemoteConfigs: [[credentialsId: 'GITHUB_PAT_DF', url: 'https://github.com/df-batch2026/tetris.git']])
            }
            }
        stage('Install') {
            steps {
                dir(env.APP_DIR) {
                    sh 'node -v && npm -v'
                    sh 'npm ci'
                }
            }
        }
        stage('Build') {
            steps {
                dir(env.APP_DIR) { sh 'npm run build' }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    test -f ${APP_DIR}/${BUILD_DIR}/index.html
                    mkdir -p ${DEPLOY_DIR}
                    rsync -a --delete ${APP_DIR}/${BUILD_DIR}/ ${DEPLOY_DIR}/
                '''
            }
        }
    }

    post {
        success { echo "Deployed to ${DEPLOY_DIR}" }
        failure { echo 'Build or deploy failed, check the console output' }
    }
}
