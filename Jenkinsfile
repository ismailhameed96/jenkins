
pipeline {
    agent any

    triggers {
        pollSCM('H/1 * * * *')
    }

    stages {

        stage('Pull Latest Code') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building website...'
                sh 'test -f index.html'
            }
        }

        stage('Deploy to Azure VM') {
            steps {
                sh '''
                    cp index.html /var/www/html/index.html
                    chmod 644 /var/www/html/index.html
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'curl -f http://localhost/'
            }
        }
    }

    post {
        success {
            echo 'Website deployed successfully!'
        }

        failure {
            echo 'Website deployment failed!'
        }
    }
}
