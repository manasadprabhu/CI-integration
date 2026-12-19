pipeline{
  agent any
  stages{
    stage('Checkout'){
      steps{
        checkout scm
      }
    }

    stage('Build'){
      steps{
        echo "Checking python applications"
        bat 'python -m py_compile app.py'
      }
    }

    stage('Test'){
      steps{
        echo "Executing automted tests"
        bat 'python -m unittest app'
      }
    }

    stage('Run'){
      steps{
        bat 'python -m app.py'
      }
    }
  }

post{
  success{
       echo "CI integration completed successfully"
  }
  failure{
       echo "CI integration failed"
  }
}
}
   
