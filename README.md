# Gaming Application – End-to-End DevSecOps CI/CD Pipeline

## Project Overview

This project demonstrates an automated DevSecOps CI/CD pipeline for a Java-based gaming application deployed on AWS EC2.

The pipeline integrates continuous integration, automated testing, static code analysis, vulnerability scanning, containerization, image publishing and continuous deployment using industry-standard DevOps tools.

## Project Objectives

- Automate application build, testing and deployment.
- Integrate security scanning into the CI/CD lifecycle.
- Enforce code quality using SonarQube Quality Gates.
- Containerize the Java application using Docker.
- Publish Docker images to Docker Hub.
- Automate pipeline execution using GitHub Webhooks.

## Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Webhook]
    C --> D[Jenkins on AWS EC2]
    D --> E[Git Checkout]
    E --> F[Maven Compile]
    F --> G[Maven Test]
    G --> H[Trivy Filesystem Scan]
    H --> I[SonarQube Analysis]
    I --> J{Quality Gate}
    J -->|Failed| K[Pipeline Stopped]
    J -->|Passed| L[Maven Package]
    L --> M[Docker Build and Tag]
    M --> N[Trivy Image Scan]
    N --> O[Docker Hub Push]
    O --> P[Docker Deployment on EC2]
    P --> Q[Gaming Application - Port 8091]
```

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud infrastructure |
| Ubuntu Linux | Server operating system |
| Git | Version control |
| GitHub | Source code management |
| Jenkins | CI/CD automation |
| Java 17 | Build and runtime environment |
| Maven | Build and dependency management |
| SonarQube | Static code analysis |
| Trivy | Security vulnerability scanning |
| Docker | Application containerization |
| Docker Hub | Container image registry |
| GitHub Webhooks | Automated pipeline triggers |
| AWS Security Groups | Network access control |

## Infrastructure Configuration

Two AWS EC2 instances are used for the project.

### Jenkins Server

- Jenkins
- Java 17
- Maven
- Docker
- Trivy
- Git
- Application container

### SonarQube Server

- SonarQube Community Build
- Static code analysis
- Quality Gate evaluation
- Webhook integration with Jenkins

## Port Configuration

| Service | Port |
|---|---|
| SSH | 22 |
| Jenkins | 8080 |
| SonarQube | 9000 |
| Gaming Application | 8091 |
| Application container | 8080 |

## CI/CD Pipeline Stages

### 1. Git Checkout

Retrieves the latest application source code from the GitHub repository.

### 2. Compile

Compiles the Java source code using Maven.

```bash
mvn compile
```

### 3. Test

Executes application unit tests.

```bash
mvn test
```

### 4. Trivy Filesystem Scan

Scans project files and dependencies for security vulnerabilities.

```bash
trivy fs --format table -o fs-report.txt .
```

### 5. SonarQube Analysis

Performs static code analysis to identify security issues, reliability issues, maintainability issues and code duplication.

### 6. Quality Gate

Evaluates the application against configured quality standards. The pipeline stops if the Quality Gate fails.

### 7. Maven Build

Packages the application into a JAR artifact.

```bash
mvn package
```

### 8. Docker Build and Tag

Creates the Docker image and assigns a registry-compatible tag.

```bash
docker build -t gaming-application .
docker tag gaming-application nitish2605/gaming-application:latest
```

### 9. Trivy Image Scan

Scans the Docker image for vulnerabilities.

```bash
trivy image --format table -o image-report.txt nitish2605/gaming-application:latest
```

### 10. Docker Hub Push

Publishes the Docker image to Docker Hub.

```bash
docker push nitish2605/gaming-application:latest
```

### 11. Application Deployment

Deploys the application as a Docker container on AWS EC2.

```bash
docker run -d \
  --name gaming-app \
  --restart unless-stopped \
  -p 8091:8080 \
  nitish2605/gaming-application:latest
```

During subsequent pipeline executions, the existing application container is replaced with the updated version.

## Dockerfile

```dockerfile
FROM eclipse-temurin:17-jre

EXPOSE 8080

ENV APP_HOME=/usr/src/app

WORKDIR $APP_HOME

COPY target/*.jar app.jar

CMD ["java", "-jar", "app.jar"]
```

## Automated Pipeline Trigger

GitHub Webhooks are integrated with Jenkins to trigger the CI/CD pipeline automatically whenever changes are pushed to the main branch.

SonarQube Webhooks notify Jenkins when code analysis and Quality Gate evaluation are completed.

## Security Implementation

- SonarQube static code analysis.
- Automated Quality Gate enforcement.
- Trivy filesystem vulnerability scanning.
- Trivy container image vulnerability scanning.
- Jenkins credential management.
- Docker Hub token-based authentication.
- GitHub webhook signature verification.
- AWS Security Group access controls.

## Jenkins Credentials

| Credential ID | Purpose |
|---|---|
| sonar-token | SonarQube authentication |
| docker-cred | Docker Hub authentication |
| github-webhook-secret | GitHub webhook verification |

Sensitive credentials are stored in Jenkins rather than hardcoded in the pipeline.

## Docker Hub Repository

https://hub.docker.com/r/nitish2605/gaming-application

Pull the application image:

```bash
docker pull nitish2605/gaming-application:latest
```

Run the application locally:

```bash
docker run -d -p 8091:8080 nitish2605/gaming-application:latest
```

Access the application:

http://localhost:8091

## Project Screenshots

- AWS EC2 infrastructure
- Successful Jenkins pipeline
- SonarQube analysis dashboard
- Quality Gate results
- Trivy filesystem scan report
- Trivy container image scan report
- Docker Hub image repository
- Running Docker container
- GitHub webhook delivery
- Deployed gaming application

## Key Learning Outcomes

- End-to-end CI/CD pipeline implementation.
- AWS cloud infrastructure configuration.
- Jenkins declarative pipeline development.
- DevSecOps security tool integration.
- Docker image creation and registry management.
- Automated application deployment.
- Webhook-based automation.
- Network, authentication and pipeline troubleshooting.

## Future Enhancements

- Kubernetes deployment using Amazon EKS.
- Infrastructure provisioning using Terraform.
- Configuration management using Ansible.
- Monitoring using Prometheus and Grafana.
- Automated vulnerability threshold enforcement.
- Blue-green deployment and automatic rollback.
- HTTPS and secure reverse proxy configuration.
- Version-specific Docker image tags.

## Project Limitations

This project is designed as a hands-on DevSecOps learning environment. Trivy generates vulnerability reports without currently enforcing blocking thresholds. Application deployment follows an in-place replacement strategy.

## Acknowledgements

Original application and project reference:

https://github.com/VM2322/Vivek-s-Gaming-Application/

## Author

**M N Nitish Kumar**

DevOps and AWS Cloud Enthusiast

GitHub: https://github.com/nkmn262002
