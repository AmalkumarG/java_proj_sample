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
            sh "cd extract"
            sh "jar -xvf extract/java-tomcat-maven-example.war"
        }
     }
    }
}