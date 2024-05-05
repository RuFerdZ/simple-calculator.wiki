## Project Structure

### /env directory

1. The `/env` directory contains the environment specific Jenkins jobs.
   - `env/dev`
   - `env/staging`
   - `env/prod`

2. Under each environment are 2 Jenkins files:
   - `Jenkins-<env>`: This file is responsible for running the CICD job.
   - `<env>-api-testing`: This file is responsible for running the automated API testing after the application is deployed.

### /src directory

- This directory holds the source code.
  - `src/main`: This directory contains the API implementation.
  - `src/test`: This directory contains the unit tests.

### Dockerfile

- This file contains the necessary steps to create an image for this codebase.

### build.gradle

- This file contains all the dependencies and their configurations.

<p align="center">
    <img src="https://github.com/RuFerdZ/simple-calculator/assets/37113657/005c7b7f-f4a3-4f0e-9014-a0a563ee8d6e" alt="image" style="max-width: 50%; height: auto;">
</p>

## Dependencies

The following dependencies were used in the development of this API:

- Java JDK 17 ☕: The Java Development Kit provides the environment for building Java-based applications.
- Gradle v8.7 🛠️: The build tool/plugin used to build and compile our Java application.
- Spring Boot v2.7.4 🍃: The Java framework we used to simplify building our simple-calculator REST API.
- SonarQube v4.4.1.3373 🔍: To let SonarQube server associate with the codebase.
