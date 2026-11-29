# Python Application – End-to-End DevOps CI/CD Pipeline

## Project Overview

This project demonstrates an end-to-end DevOps CI/CD pipeline for a Python application using Jenkins, Docker, SonarQube, Trivy, Docker Hub, and Docker Compose.

The pipeline automates source code checkout, dependency installation, testing, code quality analysis, Docker image creation, vulnerability scanning, image publishing, and application deployment on AWS EC2.

## Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins CI/CD Pipeline
    |
    +--> Code Checkout
    |
    +--> Install Dependencies
    |
    +--> Test
    |
    +--> SonarQube Code Analysis
    |
    +--> Quality Gate
    |
    +--> Docker Image Build
    |
    +--> Trivy Vulnerability Scan
    |
    +--> Push Image to Docker Hub
    |
    +--> Docker Compose Deployment
    |
    v
Python Application Running on AWS EC2
    |
    v
Browser Access
```

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Hosts Jenkins and the application |
| Git & GitHub | Source code management |
| Jenkins | CI/CD automation |
| Python | Application development |
| Pytest | Application testing |
| SonarQube | Code quality analysis |
| Docker | Application containerization |
| Trivy | Container vulnerability scanning |
| Docker Hub | Docker image repository |
| Docker Compose | Application deployment |
| Linux | Server administration |

## Project Structure

```text
python-docker-jenkins/
│
├── python-docker-demo-main/
│   ├── app.py
│   ├── requirements.txt
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── templates/
│   └── static/
│
└── README.md
```

## CI/CD Pipeline Stages

### 1. Code Checkout

Jenkins retrieves the latest source code from the GitHub repository.

### 2. Install Dependencies

Installs the required Python dependencies:

```bash
pip3 install -r requirements.txt
pip3 install pytest
```

### 3. Test

Jenkins checks for Python test files and executes Pytest when test files are available.

### 4. Code Quality Analysis

SonarQube analyzes the source code to identify code quality issues and potential bugs.

### 5. Quality Gate

Jenkins waits for the SonarQube Quality Gate result. The pipeline stops if the Quality Gate fails.

### 6. Docker Build and Tag

Builds the Docker image and creates two tags:

```bash
docker build -t akhila8/python:latest .
docker build -t akhila8/python:version1 .
```

### 7. Trivy Vulnerability Scan

Scans the Docker image for HIGH and CRITICAL vulnerabilities.

```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 akhila8/python:version1
```

The pipeline fails this stage if HIGH or CRITICAL findings are detected.

### 8. Push Image to Docker Hub

After a successful security scan, Jenkins authenticates with Docker Hub using Jenkins credentials and pushes the image.

Docker Hub Repository:

https://hub.docker.com/r/akhila8/python

### 9. Deploy Using Docker Compose

Docker Compose deploys the application using the image published to Docker Hub.

Example `docker-compose.yml`:

```yaml
services:
  python-app:
    image: akhila8/python:version1
    container_name: python-flask-app
    ports:
      - "5000:8000"
    restart: unless-stopped
```

Deploy the application:

```bash
docker compose up -d
```

Check running containers:

```bash
docker compose ps
```

View application logs:

```bash
docker compose logs
```

Stop the application:

```bash
docker compose down
```

### 10. Email Notification

Jenkins sends an email notification after pipeline execution containing:

- Job name
- Build number
- Build status
- Build URL

## Jenkins Configuration

| Configuration | Name / ID |
|---|---|
| Jenkins Job | `firstjob` |
| SonarQube Server | `mysonar` |
| SonarScanner Tool | `SonarScanner` |
| Docker Hub Credentials ID | `dockerhub` |
| Docker Hub Repository | `akhila8/python` |

Sensitive credentials are stored securely in Jenkins Credentials and are not hardcoded in the pipeline.

## Application Access

After successful deployment, access the application using:

```text
http://<EC2-PUBLIC-IP>:5000
```

Ensure the EC2 Security Group allows inbound TCP traffic on port `5000`.

## Useful Docker Commands

Check running containers:

```bash
docker ps
```

List Docker images:

```bash
docker images
```

View application logs:

```bash
docker logs python-flask-app
```

Stop the application:

```bash
docker stop python-flask-app
```

Remove a container:

```bash
docker rm python-flask-app
```

## Key DevOps Concepts Practiced

- CI/CD pipeline automation using Jenkins.
- GitHub integration with Jenkins.
- Python dependency installation and testing.
- Static code analysis using SonarQube.
- Quality Gate integration.
- Docker image building and tagging.
- Container vulnerability scanning using Trivy.
- Docker Hub image publishing.
- Application deployment using Docker Compose.
- AWS EC2 and Security Group configuration.
- Linux administration and troubleshooting.
- Jenkins email notifications.

## Author

**Akhila Reddy**

GitHub: https://github.com/AkhilaReddy08

<img width="1882" height="900" alt="image" src="https://github.com/user-attachments/assets/cccefad4-d777-4ea5-b67b-2778965061d7" />
<img width="1910" height="1016" alt="image" src="https://github.com/user-attachments/assets/49f9295a-3b14-4a22-a317-4234d71e9486" />
<img width="1911" height="1033" alt="image" src="https://github.com/user-attachments/assets/a2321541-eb7a-4729-8dd5-5b6cb604663d" />
<img width="1902" height="690" alt="image" src="https://github.com/user-attachments/assets/00454caf-add9-47f8-a3ca-70933c8e03a9" />

---

*This project was developed as a hands-on DevOps project to practice CI/CD automation, containerization, security scanning, and application deployment on AWS EC2.*
