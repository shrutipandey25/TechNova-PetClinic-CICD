pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw clean package'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                sh 'sudo cp target/*.war /opt/tomcat/webapps/petclinic.war'
                sh 'sudo systemctl restart tomcat'
            }
        }
    }

    post {
        success {
            echo 'Pet Clinic deployed successfully.'
        }

        failure {
            echo 'Pet Clinic deployment failed.'
        }
    }
}