pipeline {
  agent any
  environment {
    IMAGE_NAME = "rocky-demo:latest"
    CONTAINER_NAME = "rocky-demo-container"
  }
  stages {
    stage('Clone') {
      steps { git url: 'https://github.com/your-username/rocky-docker-jenkins-sample.git', branch: 'main' }
    }
    stage('Build Docker Image') {
      steps { sh 'docker build -t ${IMAGE_NAME} .' }
    }
    stage('Run Container') {
      steps {
        sh '''
          if docker ps -a --format '{{.Names}}' | grep -w ${CONTAINER_NAME}; then
            docker rm -f ${CONTAINER_NAME} || true
          fi
          docker run -d --name ${CONTAINER_NAME} -p 8080:80 ${IMAGE_NAME}
          docker ps -a
        '''
      }
    }
    stage('Smoke Test') {
      steps {
        sh '''
          sleep 2
          if curl -sS --fail http://localhost:8080 >/dev/null; then
            echo "Site reachable on localhost:8080"
          else
            echo "Site not reachable from Jenkins node"
            exit 1
          fi
        '''
      }
    }
  }
}
