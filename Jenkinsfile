pipeline {
    agent any

    stages {
        stage('Compile') {
            steps {
                // on Windows agents use bat
                bat 'javac dict.java'
            }
        }

        stage('Run') {
            steps {
                // run the class (use the correct class name)
                bat 'java dict'
            }
        }
    }
}
