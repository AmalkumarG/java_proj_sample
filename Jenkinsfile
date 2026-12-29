pipeline{
    agent{
        label 'node1'
    }
    tools{
        maven "maven123"
    }
    stages{
     stage('build'){
        steps{
            echo "this is build stage"
            sh "mvn clean package"
        }
     }   
     stage('deploy'){
        steps{
            echo "this is test stage"
            sh "mkdir -p extract"
            sh "cp target/java-tomcat-maven-example.war extract"
            dir('extract/'){
                sh "jar -xvf java-tomcat-maven-example.war"
                sh "rm -rf java-tomcat-maven-example.war"
            }
            sh "sudo rm -rf /opt/tomcat/myapp_dir/*"
            sh "sudo cp -r extract/* /opt/tomcat/myapp_dir/"
            sh "sudo systemctl restart tomcat.service"
            
        }
     }
    }
}