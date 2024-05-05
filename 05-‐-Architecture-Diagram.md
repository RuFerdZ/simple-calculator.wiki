### High-level Architecture Diagram

The diagram below gives an overview of the architecture of our CICD pipeline.

![image](https://github.com/RuFerdZ/simple-calculator/assets/37113657/4dd8970c-0388-4697-b2bd-cc9d86e5b57f)

### Interaction and Flow

As per the above architecture diagram, all features and fixes will be merged to the `dev` branch, which will in turn trigger the `dev` Jenkins pipeline job on the Jenkins server via the webhook. This will start the “CICD job”, which will run code quality checks via SonarQube, run the unit tests, build the docker image, and push the image to the Azure Container Registry (ACR) via Azure CLI. This marks the end of the Continuous Integration part.

In the Continuous Deployment stage (still in the same pipeline), it will get the image from ACR and deploy it on the environment specific Azure App Service via Azure CLI. Once the deployment is completed, the CICD job will send a notification to the environment specific Slack channel about the status of the CICD job.

If the deployment is successful, it will trigger the “API Testing job” which will import our environment specific Postman collection, from our Postman workspace to the command line API testing tool Newman and run all the API tests on the deployed application. Once the tests are completed, the API testing job will send a notification to the environment specific Slack channel about the status of the test results. This marks the successful deployment of our dev environment.

Developers will do manual testing on this deployment to see everything works fine, and then they will merge it to the `staging` branch which will trigger the pipeline for the staging environment. It will follow the same steps for CICD and testing as mentioned for the dev environment above.

QA’s and/or product owners will run tests on this deployment. Once the staging deployment is tested and is scheduled to go live, it will be merged to the `master` branch (production environment). This will trigger the production pipeline and will go through the same stages as above dev pipeline.

We have integrated Azure Log Analytics Workspaces to collect logs from our Azure App Services, and Azure Monitor to monitor our containers and visualize them through Azure Managed Grafana service.
