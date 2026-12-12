pipeline {
    agent any

    environment {
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')
        EC2_IP = "16.179.253.208"
    }

    stages {
        stage('Checkout App') {
            steps {
                git branch: 'main', url: 'https://github.com/hiraahmadcui/banking-app.git'
            }
        }
        
        stage('Checkout Tests') {
            steps {
                dir('selenium-tests') {
                    git branch: 'main', url: 'https://github.com/hiraahmadcui/selenium-tests.git'
                }
            }
        }

        stage('Build and Deploy App') {
            steps {
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'
                sh 'docker compose -f docker-compose-jenkins.yml down || true'
                sh 'docker compose -f docker-compose-jenkins.yml up -d'
                sleep 15 
            }
        }

        stage('Run Selenium Tests') {
            steps {
                sh 'docker build -t my-selenium-tests ./selenium-tests'
                sh 'docker run --rm --network host -e APP_URL=http://$EC2_IP:9090 my-selenium-tests'
            }
        }
    }

    post {
        success {
            emailext (
                subject: "Tests PASSED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "The automated tests for your push have successfully passed. The app is deployed at http://${EC2_IP}:9090",
                to: emailextrecipients([
                    [$class: 'CulpritsRecipientProvider'],
                    [$class: 'RequesterRecipientProvider']
                ]) + ", hiraahmadcui@gmail.com",
                from: "hiraahmadcui@gmail.com"
            )
        }
        failure {
            emailext (
                subject: "Tests FAILED: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
                body: "The automated tests for your push FAILED. Check Jenkins for details.",
                to: emailextrecipients([
                    [$class: 'CulpritsRecipientProvider'],
                    [$class: 'RequesterRecipientProvider']
                ]) + ", hiraahmadcui@gmail.com",
                from: "hiraahmadcui@gmail.com"
            )
        }
    }
}
