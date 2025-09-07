pipeline {
    agent any
    environment {
        DIRECTORY_PATH= 'C:/Users/burnm/OneDrive/Documents/DEAKIN/T2 2025/SIT223/8.1C'
        TESTING_ENVIRONMENT= "SIT223 6.1P"
        PRODUCTION_ENVIRONMENT= "Matt"
        
    }
    stages{
        stage('Build'){
            steps{
                echo "Build and compile the code:"
                echo "Tool: Maven"
            }
        }
        stage('Unit and Integration Tests'){
            steps{
                echo "Running the unit tests to check code function and integration checks:"
                echo "Tool: JUnit (unit), Postman (integration)"
            }
        }
        stage('Code Analysis'){
            steps{
                echo "Check the quality of the code:"
                echo "Tool: Checkstyle"
            }
        }
        stage('Security Scan'){
            steps{
                echo "Performing security scan to identify any vulnerabilities:"
                echo "Tool: Snyk"
            }
        }
        stage('Deploy to Staging'){
            steps{
                echo "Deploy code to staging server:"
                echo "Tool: Docker"
            }
        }
        stage('Integration Tests on Staging'){
            steps{
                echo "Running integration tests on staging environment to ensure function:"
                echo "Tool: Cypress"
            }
        }
        stage('Deploy to Production'){
            steps{
                echo "Deploy the application to production server:"
                echo "Tool: Kubernetes"
            }
        }
    }
}
