pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                bat 'git clone https://github.com/YOUR_USERNAME/html_dockercompose-.git || echo Repo already exists'
            }
        }

        stage('Build Image') {
            steps {
                bat 'docker compose build'
            }
        }

        stage('Run Service') {
            steps {
                bat 'docker compose up -d'
            }
        }

        stage('Smoke Test') {
            steps {
                // Windows equivalent of sleep
                bat 'timeout /T 2 /NOBREAK'
                
                // Use curl and type instead of cat
                bat 'curl -s http://localhost:8080 > html_output.txt'
                bat 'type html_output.txt'
            }
        }
    }

    post {
        always {
            bat 'docker compose down'
            archiveArtifacts artifacts: 'html_output.txt', allowEmptyArchive: true
        }
    }
}
