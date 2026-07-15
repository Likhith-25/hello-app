pipeline {

    agent {
        label 'agent1'
    }

    triggers {
        cron('H/5 * * * *')
    }

    stages {

        stage('Clone Repository') {
            steps {
                git 'https://github.com/yourusername/HelloWorld.git'
            }
        }

        stage('Compile Java') {
            steps {
                sh 'javac App.java'
            }
        }

        stage('Run Program') {
            steps {
                sh 'java App'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t hello-world-java .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh '''
                docker rm -f hello-container || true
                docker run --name hello-container hello-world-java
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline Completed Successfully!'
        }

        failure {
            echo 'Pipeline Failed!'
        }
    }
}
