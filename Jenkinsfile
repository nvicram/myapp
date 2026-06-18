pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Downloading code from GitHub...'
                checkout scm
            }
        }

        stage('Verify Environment') {
            steps {
                sh 'pwd'
                sh 'ls -la'
                sh 'python3 --version'
                sh 'pip3 --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Python packages...'
                sh 'python3 -m pip install -r requirements.txt'
            }
        }

        stage('Run Application') {
            steps {
                echo 'Running Python application...'
                sh 'python3 app.py'
            }
        }

        stage('Execute Test Cases') {
            steps {
                echo 'Running Pytest...'
                sh 'pytest'
            }
        }

        stage('Generate Build Report') {
            steps {
                sh '''
                echo "Build Number: ${BUILD_NUMBER}" > report.txt
                echo "Build Status: SUCCESS" >> report.txt
                echo "Build Time: $(date)" >> report.txt
                '''
            }
        }

        stage('Archive Report') {
            steps {
                archiveArtifacts artifacts: 'report.txt'
            }
        }
    }

    post {

        always {
            echo 'Pipeline Execution Completed'
        }

        success {
            echo 'Build Successful'
        }

        failure {
            echo 'Build Failed'
        }

        cleanup {
            cleanWs()
        }
    }
}
