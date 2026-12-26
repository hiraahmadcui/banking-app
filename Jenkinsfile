pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'hiracui'
        IMAGE_NAME     = "hiracui/web-app"
        IMAGE_TAG      = "v${BUILD_NUMBER}"
        KUBECONFIG     = "/var/jenkins_home/k3s.yaml"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('Deploy to K3s') {
            steps {
                sh '''
                    kubectl --kubeconfig ${KUBECONFIG} set image deployment/web web=${IMAGE_NAME}:${IMAGE_TAG}
                    kubectl --kubeconfig ${KUBECONFIG} rollout status deployment/web --timeout=120s
                '''
            }
        }
    }
}
