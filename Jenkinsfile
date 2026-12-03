pipeline{
    agent{
        label 'node1'
    }

    stages{
        stage("build"){
            steps{
                echo "this is build stage"
            }
        }
        stage("deploy"){
            steps{
                echo "this is deploy stage"
            }
        }
    }
}