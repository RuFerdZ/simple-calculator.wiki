## Dockerfile
```Dockerfile
# Use the official OpenJDK 8 image as the base image
FROM openjdk:17-jdk-alpine

# Set the working directory in the container
WORKDIR /app

# Copy the Gradle files
COPY build.gradle settings.gradle gradlew /app/

# Copy the Gradle wrapper properties
COPY gradle /app/gradle

# Copy the application source code
COPY src /app/src

# Build the application
RUN ./gradlew build

# Expose the port that the Spring Boot application will run on
EXPOSE 8080

# Specify the command to run your application
CMD ["java", "-jar", "build/libs/calculator-0.0.1-SNAPSHOT.jar"]
```


## CICD Pipeline

```groovy
pipeline {

    agent any // Run on any available agent

    tools { // Define tools used in the pipeline
        gradle 'Gradle 8.7' // Use Gradle version 8.7
    }

    stages { // Define pipeline stages
        stage('Create build executable') { // Stage for creating build executable
            steps {
                sh 'chmod +x gradlew' // Make gradlew executable
            }
        }

        stage('SonarQube Analysis') { // Stage for SonarQube analysis
            steps {
                sh "./gradlew sonar" // Run SonarQube analysis
            }
        }

        stage('Running Unit tests') { // Stage for running unit tests
            steps {
                sh './gradlew test'  // Run tests
            }
        }

        stage('Docker Build') { // Stage for building Docker image
            steps {
                sh 'docker build -t simplecalculatorregistry.azurecr.io/calculator-api-dev:latest .' // Build Docker image
            }
        }

        stage('Push to Azure Container Registry') { // Stage for pushing image to Azure Container Registry
            steps {
                azureCLI commands: [ // Use Azure CLI commands
                    [exportVariablesString: '', script: 'az acr login -n simpleCalculatorRegistry'], // Login to ACR
                    [exportVariablesString: '', script: 'docker push simplecalculatorregistry.azurecr.io/calculator-api-dev:latest'] // Push image to ACR
                ],
                principalCredentialId: 'azure-jenkins-app-auth' // Use Azure credentials
            }
        }

        stage('Deploy to Azure App Services') { // Stage for deploying to Azure App Services
            steps {
                azureCLI commands: [ // Use Azure CLI commands
                    [exportVariablesString: '', script: 'az acr login -n simpleCalculatorRegistry'], // Login to ACR
                    [exportVariablesString: '', script: 'az webapp restart --name simple-calculator-api-dev --resource-group fusion-x'], // Restart App Service
                    [exportVariablesString: '', script: 'az webapp config container set --name simple-calculator-api-dev --resource-group fusion-x --docker-custom-image-name simplecalculatorregistry.azurecr.io/calculator-api-dev:latest'] // Set Docker image for App Service
                ],
                principalCredentialId: 'azure-jenkins-app-auth' // Use Azure credentials
            }
        }

        stage('Clean Workspace') { // Stage for cleaning workspace
            steps {
                sh 'docker rmi -f simplecalculatorregistry.azurecr.io/calculator-api-dev:latest' // Remove Docker image
            }
        }
    }

    post { // Post-build actions
        always { // Run always
            script {
                def pipelineStatus = currentBuild.currentResult == null ? 'RUNNING' : currentBuild.currentResult // Get pipeline status
                def color = ''
                switch (pipelineStatus) { // Set color based on status
                    case 'SUCCESS':
                        color = '#36a64f' // Green
                        break
                    case 'FAILURE':
                        color = '#ff0000' // Red
                        break
                    case 'ABORTED':
                        color = '#bdbdbd' // Grey
                        break
                    default:
                        color = '#ffbf00' // Yellow
                        break
                }

                def slackMessage = """
                    *CI/CD Pipeline Status Update*
                    *Job Name:* ${env.JOB_NAME}
                    *Build Number:* ${env.BUILD_NUMBER}
                    *Build URL:* ${env.BUILD_URL}
                    *Status:* ${pipelineStatus}
                """

                def attachment = [
                    color: color,
                    fallback: "CI/CD Pipeline Pipeline Status Update - ${env.JOB_NAME} - ${pipelineStatus}",
                    text: slackMessage
                ]

                slackSend channel: 'fx-dev', attachments: [attachment], tokenCredentialId: 'slack-auth' // Send Slack notification
            }
        }
        success { // If build is successful
            build job: 'Automated API Test Jobs/dev-api-testing' // Trigger API testing job
        }
    }
}
```

## Automated API Testing Pipeline

```groovy
pipeline {
    agent any // Define where the pipeline will run

    stages { // Define stages of the pipeline

        stage('Waiting for Deployment') { // Stage to wait for deployment
            steps {
                // Introduce a delay to wait for deployment to complete
                sleep time: 2, unit: 'MINUTES'
            }
        }

        stage('Run API Tests') { // Stage to run API tests
            steps {
                sh 'newman run https://api.postman.com/collections/9209211-b74d564a-c78b-49da-9f3d-dc2e4eea0758?access_key=PMAT-01HTBFV26VEYPW3BYV7DWYRDM4' // Run Postman API tests
            }
        }
    }

    post { // Post-build actions
        always { // Run always, regardless of build status
            script {
                def pipelineStatus = currentBuild.currentResult == null ? 'RUNNING' : currentBuild.currentResult // Get pipeline status
                def color = ''
                switch (pipelineStatus) { // Set color based on status
                    case 'SUCCESS':
                        color = '#36a64f' // Green
                        break
                    case 'FAILURE':
                        color = '#ff0000' // Red
                        break
                    case 'ABORTED':
                        color = '#bdbdbd' // Grey
                        break
                    default:
                        color = '#ffbf00' // Yellow
                        break
                }

                def slackMessage = """
                    *API Testing Status Update*
                    *Job Name:* ${env.JOB_NAME}
                    *Build Number:* ${env.BUILD_NUMBER}
                    *Build URL:* ${env.BUILD_URL}
                    *Status:* ${pipelineStatus}
                """

                def attachment = [
                    color: color,
                    fallback: "API Testing Status Update - ${env.JOB_NAME} - ${pipelineStatus}",
                    text: slackMessage
                ]

                slackSend channel: 'fx-dev' , attachments: [attachment], tokenCredentialId: 'slack-auth' // Send Slack notification
            }
        }
    }
}
```