pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Build Image') {
            steps {
                bat "docker compose build"
            }
        }

        stage('Run Service') {
            steps {
                bat "docker compose up -d"
            }
        }

        stage('Smoke Test') {
            steps {
                bat """
                    sleep 2
                    curl -s http://localhost:8082 > html_output.txt
                    cat html_output.txt
                """
            }
        }
    }

    post {
        always {
            bat "docker compose down"
            archiveArtifacts artifacts: 'html_output.txt', allowEmptyArchive: true
        }
    }
}
