
pipeline {
    agent any

    environment {
        KUBECONFIG = 'C:\\Users\\Pornima\\.kube\\config'
    }


    stages {

        stage('Checkout') {
            steps {
                echo 'Checking Hospital Management project source code'
                checkout scm
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Building Hospital Management System using Maven'
                bat 'mvn clean compile'
            }
        }

        stage('Maven Test') {
            steps {
                echo 'Running Maven tests'
                bat 'mvn test'
            }
        }

        stage('Check Docker') {
    steps {
        bat 'where docker'
        bat 'docker --version'
        bat 'docker info'
    }
}

        stage('Docker Build') {
            steps {
                echo 'Building Hospital Management Docker image'
                bat 'docker build -t hospital-management:latest .'
            }
        }

        stage('Kubernetes Deployment') {
            steps {
                echo 'Deploying application to Kubernetes'
                bat 'kubectl apply -f kubernets\\deployment.yaml'
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Checking Kubernetes deployment'
                bat 'kubectl get deployments'
                bat 'kubectl get pods'
            }
        }
    }

    post {
        success {
            echo 'Hospital Management DevOps Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the Console Output for errors.'
        }
    }
}
