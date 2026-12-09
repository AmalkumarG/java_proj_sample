pipeline{
    agent{
        label 'node1'
    }
    options{
        skipDefaultCheckout(true)
    }
    tools{
        maven 'maven123'
    }
    stages{
        stage('clone'){
            steps{
                checkout scm
            }
        }
        stage('build'){
            steps{
                echo 'this is build stage'
                sh "mvn clean package"
            }
        }
        stage('deploy'){
            steps{
                echo 'this is deploy stage'
            }
        }
    }
}