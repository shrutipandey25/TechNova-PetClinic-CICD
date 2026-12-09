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
                sh 'sudo cp target/*.war /var/lib/tomcat9/webapps/petclinic.war'
                sh 'sudo systemctl restart tomcat9'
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