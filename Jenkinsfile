pipeline {
  agent {
    label 'node20'
  }

  options {
    timeout(time: 15, unit: 'MINUTES')
  }

  stages {
    stage('Inspect Node Pod') {
      steps {
        container('node') {
          sh '''
            echo "Running on Kubernetes pod:"
            hostname
            node --version
            npm --version
            pwd
          '''
        }
      }
    }

    stage('Run Simple App from Github pacosssssssss') {
      steps {
        container('node') {
          sh '''
            node -e "console.log('hello from a remote Jenkins Kubernetes lab')"
          '''
        }
      }
    }
  }

  post {
    always {
      deleteDir()
    }
  }
}
