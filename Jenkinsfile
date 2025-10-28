JENKINFILE
pipeline{
    agent any
    stages{
        stage('Running recipe finder'){
            steps{
                bat 'javac dict.java'
            }
        }
        stage('Building app'){
            steps{
                bat 'java dict'
            }
        }
    }
}
