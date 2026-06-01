# Docker CI/CD Pipeline

## Overview

Implemented a CI/CD workflow using GitHub Actions to validate and build a Dockerized web application.

This project demonstrates automated Docker build workflows, repository validation, CI/CD automation, and container deployment practices.

---

## Architecture

```text
Git Push
   ↓
GitHub Actions
   ↓
Dockerfile Validation
   ↓
Docker Image Build
   ↓
Pipeline Success
```

---

## Technologies

- Docker
- GitHub Actions
- Git
- YAML
- NGINX
- VS Code

---

## Implementation

- Created a Dockerfile for an NGINX web application
- Configured a GitHub Actions workflow
- Triggered pipeline execution on repository updates
- Validated Dockerfile existence
- Built a Docker image through the CI pipeline
- Confirmed successful workflow execution

---

## Commands Used

```bash
git init
git add .
git commit -m "Implemented Docker CI/CD pipeline"
git push -u origin main
```

---

## Screenshots

### Dockerfile

![Dockerfile](screenshots/dockerfile.png)

### GitHub Actions Workflow

![Workflow YAML](screenshots/workflow-yaml.png)

### Git Commit

![Git Commit](screenshots/git-commit.png)

### Actions Dashboard

![Actions Dashboard](screenshots/actions-dashboard.png)

### Pipeline Success

![Pipeline Success](screenshots/pipeline-success.png)

### Project Structure

![Project Structure](screenshots/project-structure.png)

---

## Key Outcomes

- Automated Docker image validation
- Built Docker image through GitHub Actions
- Practiced CI/CD workflow configuration
- Strengthened container automation skills
- Documented pipeline execution professionally