pipeline {
    agent any

    options {
        timestamps()
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install Apache2') {
            steps {
                sh '''
                    sudo apt update
                    sudo apt install -y apache2 curl
                '''
            }
        }

        stage('Start Apache') {
            steps {
                sh '''
                    sudo systemctl enable apache2
                    sudo systemctl restart apache2
                    sudo systemctl status apache2 --no-pager
                '''
            }
        }

        stage('HTTP Smoke Test') {
            steps {
                sh '''
                    sleep 2
                    curl -I http://localhost
                '''
            }
        }

        stage('Check Logs for 4xx and 5xx') {
            steps {
                sh '''
                    echo "=== Checking Apache access.log for 4xx / 5xx ==="
                    sudo tail -n 200 /var/log/apache2/access.log | awk '$9 ~ /^[45][0-9][0-9]$/ {print}'
                '''
            }
        }
    }

    post {
        always {
            echo "Pipeline finished"
        }
    }
}
