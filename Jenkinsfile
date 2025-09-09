pipeline {
  agent any
  stages {
    stage('Plan') {
      steps {
        echo 'to plan the development application'
      }
    }

    stage('Code') {
      steps {
        echo 'Start working on the code development'
      }
    }

    stage('Build') {
      parallel {
        stage('Build') {
          steps {
            echo 'to build the code'
          }
        }

        stage('test') {
          steps {
            echo 'to test the application'
          }
        }

        stage('deploy') {
          steps {
            echo 'to deploy the app'
          }
        }

        stage('operate') {
          steps {
            echo 'to access the app'
          }
        }

      }
    }

  }
}