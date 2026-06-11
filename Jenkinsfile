pipeline {

    agent any
 
    stages {

        stage('Checkout Code') {

            steps {

                // This step automatically pulls the code from your GitHub repository

                checkout scm

            }

        }
 
        stage('Deploy to Nginx') {

            steps {

                echo 'Deploying index.html to Nginx web directory...'

                // This copies the index.html from Jenkins' workspace to the Nginx folder

                sh 'cp index.html /var/www/html/index.html'

                echo 'Deployment complete!'

            }

        }

    }

}
 
