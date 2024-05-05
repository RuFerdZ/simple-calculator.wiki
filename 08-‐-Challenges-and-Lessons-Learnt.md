1. 🛠️ **Azure App Service Deployment Issue:**
   We encountered an issue where Azure app service was not deployed even though continuous deployment was enabled, and the pipeline succeeded in running the container. It only worked once the App service was restarted before the deployment. To address this, a solution was implemented within the pipeline to automatically restart the app service before the deployment.

2. 🖥️ **SonarQube RAM Usage Issue:**
   Another issue arose with the excessive RAM usage of SonarQube on the Jenkins server. This resulted in slowed job performance and occasional server crashes due to high RAM utilization. To mitigate this issue, we increased the RAM capacity from 4GB to 8GB, as Docker, Jenkins, and SonarQube were concurrently running. The recommended minimum requirement for these is as follows:
   - Docker container – 2 GB
   - Jenkins – 1 GB
   - SonarQube – 2GB
   Therefore, 8GB was allocated for RAM. In addition, we edited the kernel system limits file to cap the SonarQube memory utilization instead of utilizing the entire available memory possible.

3. ⚙️ **Pipeline Job Execution Issue:**
   The next issue we faced was in an instance where all the 3 pipelines were running at once. Each pipeline has 2 jobs, therefore altogether it will be 6 jobs. By default, Jenkins has set for only 2 parallel build executors to run, we had to increase this to 6 to accommodate any chances of all jobs running together without getting halted/aborted along the way.
