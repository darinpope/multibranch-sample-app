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
                branch 'fix-123' // Only run this stage for the 'fix-123' branch
            }
      steps {
        echo "this runs only for the fix-123"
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
