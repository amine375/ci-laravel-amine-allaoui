pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                echo 'Cloning repository...'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing dependencies...'
                sh 'composer install --no-interaction --prefer-dist'
            }
        }

        stage('Laravel Check') {
            steps {
                echo 'Running Laravel checks...'
                sh 'cp .env.example .env'
                sh 'touch database/database.sqlite'
                sh 'php artisan key:generate'
                sh 'php artisan config:cache'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running tests...'
                sh 'php artisan migrate --force'
                sh 'php artisan test'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed: SUCCESS'
        }
        failure {
            echo 'Pipeline completed: FAILURE'
        }
    }
}
