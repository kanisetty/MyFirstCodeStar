pipeline {
    agent any

    // Optional: If you configured Maven in Jenkins UI (see Step 2), 
    // you can automatically add it to the PATH here.
    // tools {
    //     maven 'Maven-3.9.0' 
    // }

    stages {
        stage('Checkout Code') {
            steps {
                // This pulls the code from your GitHub repo
                checkout scm 
            }
        }
        
        stage('Maven Clean & Package') {
            steps {
                // Runs the maven command
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Maven Test') {
            steps {
                sh 'mvn test'
            }
        }
    }
}
