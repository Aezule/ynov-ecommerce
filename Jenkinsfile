node {
  def services = ['api', 'worker', 'admin']
  def imageName = 'TON_DOCKERHUB_USER/ynov-ecommerce'
  def imageTag = env.BUILD_NUMBER ?: 'latest'

  stage('Checkout') {
    checkout scm
  }

  stage('Test') {
    def parallelStages = [:]

    services.each { svc ->
      parallelStages[svc] = {
        stage("Test ${svc}") {
          dir(svc) {
            sh 'npm ci'
            sh 'npm test'
          }
        }
      }
    }

    parallel parallelStages
  }

  stage('Build Docker image') {
    sh "docker build -t ${imageName}:${imageTag} -t ${imageName}:latest ."
  }

  if (env.BRANCH_NAME == 'main') {
    stage('Push Docker image') {
      withCredentials([usernamePassword(
        credentialsId: 'dockerhub-creds',
        usernameVariable: 'DOCKER_USER',
        passwordVariable: 'DOCKER_PASS'
      )]) {
        sh """
          set +x
          echo "\$DOCKER_PASS" | docker login -u "\$DOCKER_USER" --password-stdin
          docker push ${imageName}:${imageTag}
          docker push ${imageName}:latest
          docker logout
        """
      }
    }
  }
}