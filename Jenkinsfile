pipeline {

    agent any

    stages {

        stage('Clone Repository') {

            steps {

                git branch: 'main',
                url: 'https://github.com/simhadrigadu12/docker-project.git'

            }
        }

        stage('Build Docker Image') {

            steps {

                bat 'docker build -t docker-project .'

            }
        }

        stage('Stop Old Container') {

            steps {

                bat 'docker stop docker-container || exit 0'
                bat 'docker rm docker-container || exit 0'

            }
        }

        stage('Run Container') {

            steps {

                bat 'docker run -d -p 9090:80 --name docker-container docker-project'

            }
        }
    }
}