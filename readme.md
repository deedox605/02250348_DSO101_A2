# Assignment II – Jenkins CI/CD Pipeline (DSO101)

**Student ID:** 02250348  

---

## 1. Project Overview

This assignment involved setting up a Jenkins pipeline to automate the build, test, and deployment of the Todo List application from Assignment 1. The pipeline checks out code from GitHub, installs dependencies, runs unit tests, builds a Docker image, and pushes it to DockerHub.

---

## 2. Tools & Technologies

| Tool | Purpose |
|------|---------|
| Jenkins | CI/CD automation |
| GitHub | Source code hosting |
| Node.js & npm | JavaScript runtime & package management |
| Jest | Unit testing framework |
| Docker | Containerization |
| DockerHub | Container image registry |

---

## 3. Pipeline Stages

### Stage 1 – Checkout
Jenkins pulls the latest code from the main branch of the GitHub repository.

### Stage 2 – Install
Runs `npm install` inside the backend folder to install all dependencies.

### Stage 3 – Test
Runs `npm test` using Jest to execute unit tests and generate JUnit reports.

### Stage 4 – Build Docker Image
Builds a Docker image tagged as `deedox605/todo-app:latest` from the backend Dockerfile.

### Stage 5 – Push to DockerHub
Logs into DockerHub using stored Jenkins credentials and pushes the image.

---

## 4. Challenges Faced & Solutions

| Challenge | Solution |
|-----------|----------|
| Jenkins could not find Git executable | Set full path `C:\Program Files\Git\cmd\git.exe` in Jenkins Tools configuration |
| Missing `test` script in package.json | Added Jest test script and installed `jest` and `jest-junit` as dev dependencies |
| Empty files when creating via terminal | Used PowerShell `Set-Content` to write file contents |
| Jenkins password lost | Disabled security via `config.xml`, restarted Jenkins, then reset password |
| Plugin dependency errors on install | Used Jenkins "Correct" button to auto-resolve missing dependencies |

---

## 5. How the Pipeline Was Configured

1. Installed Jenkins on localhost:8080
2. Installed plugins: Pipeline, NodeJS, GitHub, Docker Pipeline
3. Configured NodeJS 20.18.0 in Jenkins Tools
4. Added DockerHub credentials with ID `docker-hub-creds`
5. Created `Jenkinsfile` in the repo root with 5 stages
6. Created a Pipeline job pointing to the GitHub repo
7. Triggered builds via Build Now

---

## 6. Learning Outcomes

- Learned how to install and configure Jenkins on Windows
- Understood how to write a Jenkinsfile with multiple stages
- Gained experience managing credentials securely in Jenkins
- Learned how to integrate Jest unit testing into a CI pipeline
- Understood how Jenkins connects to GitHub and DockerHub

---

## 7. Project Links

- **GitHub Repository:** https://github.com/deedox605/DSO-101-FINAL
- **Live Deployment:** https://fe-todo-02250348-1.onrender.com
- **DockerHub Image:** https://hub.docker.com/r/deedox605/todo-app

