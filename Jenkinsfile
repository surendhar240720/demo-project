pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "surendhar2407/demo-project"
        DOCKER_TAG = "${BUILD_NUMBER}"
        DEPLOY_SERVER = "44.199.242.86"
    }

    stages {

        stage('Clone Code') {
            steps {
                git branch: 'main',
                    credentialsId: 'git-for-jk',
                    url: 'https://github.com/surendhar240720/demo-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} .
                """
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh '''
                    echo $PASS | docker login -u $USER --password-stdin
                    '''
                }
            }
        }

        stage('Push Image') {
            steps {
                sh """
                docker push ${DOCKER_IMAGE}:${DOCKER_TAG}
                """
            }
        }

        stage('Deploy to VM') {
            steps {
                sshagent(['vm-ssh-key']) {
                    sh """
                    ssh -o StrictHostKeyChecking=no ec2-user@${DEPLOY_SERVER} '
                        sudo docker pull ${DOCKER_IMAGE}:${DOCKER_TAG}
                        sudo docker stop novaloc93 || true
                        sudo docker rm novaloc93 || true
                        sudo docker run -d -p 9090:9090 --name novaloc93 ${DOCKER_IMAGE}:${DOCKER_TAG}
                    '
                    """
                }
            }
        }
    }

    post {
        success {
            echo "Deployment Successful "
        }
        failure {
            echo "Pipeline Failed check Console Output"
        }
    }
}
