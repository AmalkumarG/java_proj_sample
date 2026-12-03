pipeline{
    agent{
        label 'node1'
    }
    options{
        skipDefaultCheckout(true)
    }
    tools{
        maven "maven123"
    }
    stages{
        stage("build"){
            steps{
                checkout scm
                echo "this is build stage"
                sh "mvn clean package"
            }
        }
        stage("deploy"){
            steps{
                echo "this is deploy stage"
                sh """
                    mkdir -p extract
                    cp target/java-tomcat-maven-example.war extract
                    cd extract
                    jar -xvf java-tomcat-maven-example.war
                    rm -rf java-tomcat-maven-example.war
                    sudo rm -rf /opt/tomcat/myapp_dir/*
                    sudo mv * /opt/tomcat/myapp_dir/
                    sudo systemctl restart tomcat.service
                """
            }
        }
        stage(clean){
            steps{
            sh 'rm -rf extract'
            }
        }
    }
}