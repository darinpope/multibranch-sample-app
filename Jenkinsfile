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
        branch 'fix-123'
      }
      steps {
        sh '''
        cat README.md
        '''
      }
    }

    stage('for the PR') {
      when {
        branch 'PR-123'
      }
      steps {
        echo "this runs only for the PRs"
      }
    }
    
  }
}
