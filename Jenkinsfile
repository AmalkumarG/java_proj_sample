pipeline{
    agent{
        label 'node1'
    }
    options{
        skipDefaultCheckout(true)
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