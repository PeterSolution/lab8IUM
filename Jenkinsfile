pipeline {
    agent {
        docker {
            image 'ium-trainer:1.0'
            args '--entrypoint='
        }
    }

    options {
        skipDefaultCheckout()
    }

    environment {
        HOME = '/tmp'
        UV_CACHE_DIR = '/tmp/uv-cache'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'uv venv --clear'
                sh 'uv pip install -r requirements.txt'
            }
        }

        stage('Lint') {
            steps {
                sh 'uv run ruff format --check .'
                sh 'uv run ruff check .'
            }
        }

        stage('Test') {
            steps {
                sh 'uv run pytest app/data/test.py'
            }
        }

        stage('Train') {
            steps {
                sh 'uv run python app/data/csvPrep.py'
                sh 'uv run python app/data/train.py'
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'models/model.pkl', fingerprint: true
        }
    }
}