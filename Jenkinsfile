pipeline {
  agent any

  environment {
    COMPOSE_PROJECT_NAME = 'fullstack-app'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Install Backend') {
      steps {
        dir('backend') {
          sh 'npm ci'
        }
      }
    }

    stage('Install Frontend') {
      steps {
        dir('frontend') {
          sh 'npm ci'
        }
      }
    }

    stage('Build Frontend') {
      steps {
        dir('frontend') {
          sh 'npm run build'
        }
      }
    }

    stage('Validate Docker Compose') {
      steps {
        sh 'docker compose config'
      }
    }

    stage('Build Docker Images') {
      steps {
        sh 'docker compose build --no-cache'
      }
    }

    stage('Deploy') {
      steps {
        sh 'docker compose up -d'
      }
    }

    stage('Test Containers') {
      steps {
        sh '''
          sleep 20
          docker compose ps
          curl -f http://localhost:5000/
          curl -f http://localhost:5173/
        '''
      }
    }
  }

  post {
    failure {
      sh 'docker compose logs --tail=100 || true'
    }
  }
}
