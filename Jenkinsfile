
pipeline {
    agent any

    options {
        timestamps()
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out DevShield source code'
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                sh '''
                    echo "DevShield CI/CD Pipeline"
                    echo "-------------------------"
                    echo "Current directory:"
                    pwd

                    echo "Git version:"
                    git --version

                    echo "Java version:"
                    java -version

                    echo "Repository files:"
                    ls -la
                '''
            }
        }

        stage('Pipeline Success') {
            steps {
                echo 'DevShield initial CI pipeline completed successfully!'
            }
        }
    }

    post {
        success {
            echo 'DevShield pipeline: SUCCESS'
        }
        failure {
            echo 'DevShield pipeline: FAILED'
        }
    }
}
