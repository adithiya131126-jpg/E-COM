pipeline {
    agent any

    triggers {
        githubPush()
    }

    options {
        disableConcurrentBuilds()
    }

    environment {
        IMAGE_TAG = "build-${BUILD_NUMBER}"
        COMPOSE_PARALLEL_LIMIT = '1'
        COMPOSE = 'docker compose --env-file /opt/ecom/.env.production -f docker-compose.ec2.yml'
    }

    stages {

        stage('Validate Configuration') {
            steps {
                sh '''
                    docker compose version
                    git log -1 --oneline
                    $COMPOSE config --quiet
                '''
            }
        }

        stage('Build Backend') {
            steps {
                sh '$COMPOSE build backend'
            }
        }

        stage('Build Frontend') {
            steps {
                sh '$COMPOSE build frontend'
            }
        }

        stage('Start PostgreSQL') {
            steps {
                sh '$COMPOSE up -d --wait --wait-timeout 120 postgres'
            }
        }

        stage('Database Migration') {
            steps {
                sh '$COMPOSE run --rm --no-deps backend alembic upgrade head'
            }
        }

        stage('Deploy Application') {
            steps {
                sh '$COMPOSE up -d --wait --wait-timeout 240 backend frontend'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    $COMPOSE ps

                    curl -fsS --retry 15 \
                        --retry-all-errors \
                        --retry-delay 3 \
                        --max-time 10 \
                        http://localhost:8084/api/health

                    curl -fsS -o /dev/null \
                        http://localhost:8084/

                    echo "E-COM deployed successfully!"
                '''
            }
        }
    }

    post {
        success {
            echo 'E-COM deployment successful!'
        }

        failure {
            echo 'E-COM deployment failed!'
            sh '$COMPOSE ps || true'
        }
    }
}
