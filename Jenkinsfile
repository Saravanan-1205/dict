JENKINFILE
pipeline{
    agent any
    stages{
        stage('Running recipe finder'){
            steps{
                bat 'javac dict.java'
                bat 'java dict'
            }
        }
    }
}