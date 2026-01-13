pipeline {
    agent any

    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/Niteshmishra12345/ci-cd-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ci-cd-demo:1.0 .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker rm -f ci-cd-demo-container || true
                docker run --name ci-cd-demo-container ci-cd-demo:1.0
                '''
            }
        }
    }
}
	
