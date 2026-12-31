pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                bat 'python -m py_compile hello.py'
            }
        }
        stage('Test') {
            steps {
                bat 'python hello.py'            }
        }    
    }
}
 
