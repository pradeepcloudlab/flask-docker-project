pipeline{
    agent any 
    stages{
        stage('Checkout'){
            steps{
                echo 'code checkout from github' 
            }
        }

        stage('Build'){
            steps{
                echo "Build the code"
            }
        }
        stage ('Test'){
            steps{
                echo 'test the code'
            }
        }
        stage('final Deployment at server level'){
            steps{
                echo 'Deploy the Code the Application -version 4'
            }
        }
    }
}