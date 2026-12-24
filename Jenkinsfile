
pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t surya1177/hello-world:jenkins-%BUILD_NUMBER% .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        echo %DOCKER_TOKEN%| docker login -u "%DOCKER_USER%" --password-stdin
                        if errorlevel 1 exit /b 1
                        docker push surya1177/hello-world:jenkins-%BUILD_NUMBER%
                    '''
                }
            }
        }

        stage('Kubernetes Deployment') {
            steps {
                bat 'kubectl --context docker-desktop set image deployment/hello-world-deployment hello-world=surya1177/hello-world:jenkins-%BUILD_NUMBER% -n dev'
            }
        }

        stage('Deployment Verification') {
            steps {
                bat 'kubectl --context docker-desktop rollout status deployment/hello-world-deployment -n dev --timeout=120s'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }
    }
}
