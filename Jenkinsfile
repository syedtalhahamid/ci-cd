pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/syedtalhahamid/ci-cd.git'
            }
        }

        stage('Build Docker Images') {
            steps {
                bat 'docker-compose build'
            }
        }

        stage('Run Services') {
            steps {
                bat 'docker-compose up -d'
            }
        }
    }
}

