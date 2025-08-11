pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Backend Build') {
      tools { go 'Go-1.22' }
      steps {
        dir('backend') {
          sh 'go mod tidy'
          sh 'go build -v .'
        }
      }
    }
    stage('Frontend Build') {
      tools { nodejs 'Node-20' }
      steps {
        dir('frontend') {
          sh 'npm ci || npm install'
          sh 'npm run build'
        }
      }
    }
    stage('Docker Build') {
      steps {
        sh 'docker --version'
        sh 'docker compose build'
      }
    }
  }
  post {
    always { archiveArtifacts artifacts: '**/server', allowEmptyArchive: true }
  }
}
