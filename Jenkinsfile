pipeline {
  
  agent { label "dev" };
  stages {
    
    stage('Hello') {
      steps {
        echo "hello"
      }
    }

    stage('for the fix branch') {
      when {
        branch "fix-*"
      }
      steps {
        sh '''
        cat README.md
        '''
      }
    }

    stage('for the PR') {
      when {
        branch "PR-*"
      }
      steps {
        echo "this runs only for the PRs"
      }
    }
    
  }
}
