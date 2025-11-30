# Enterprise Jenkins CI/CD Pipeline

> **Production-grade continuous integration and deployment pipeline with comprehensive security scanning and multi-stage deployment**

[![Jenkins](https://img.shields.io/badge/Jenkins-2.400+-D24939?logo=jenkins)](https://www.jenkins.io/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Overview

This repository demonstrates an enterprise-grade Jenkins CI/CD pipeline implementing industry best practices for automated builds, testing, security scanning, and multi-environment deployments. Built for scalability, security, and reliability.

**Use Case**: Automated deployment pipeline for microservices with integrated security scanning, automated testing, and staged rollouts to production environments.

## 🏗️ Pipeline Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                        JENKINS CI/CD PIPELINE                         │
└──────────────────────────────────────────────────────────────────────┘

 ┌─────────────┐      ┌─────────────┐      ┌─────────────┐
 │   GitHub    │      │   Webhook   │      │   Jenkins   │
 │   Push      │─────>│   Trigger   │─────>│   Master    │
 └─────────────┘      └─────────────┘      └─────────────┘
                                                   │
                                                   ▼
        ┌──────────────────────────────────────────────────────┐
        │              PIPELINE STAGES                          │
        └──────────────────────────────────────────────────────┘
                                 │
        ┌────────────────────────┼────────────────────────┐
        │                        │                        │
        ▼                        ▼                        ▼
 ┌─────────────┐         ┌─────────────┐         ┌─────────────┐
 │   STAGE 1   │         │   STAGE 2   │         │   STAGE 3   │
 │  Checkout   │────────>│    Build    │────────>│    Test     │
 │  & Prepare  │         │   (Docker)  │         │   (Unit +   │
 └─────────────┘         └─────────────┘         │Integration) │
                                                  └─────────────┘
                                                         │
        ┌────────────────────────────────────────────────┘
        │                        │
        ▼                        ▼
 ┌─────────────┐         ┌─────────────┐
 │   STAGE 4   │         │   STAGE 5   │
 │   Security  │────────>│   Quality   │
 │   Scanning  │         │   Gates     │
 │ (Trivy/SQ)  │         │             │
 └─────────────┘         └─────────────┘
                                │
                ┌───────────────┴──────────────┐
                │                              │
                ▼                              ▼
       ┌─────────────┐              ┌─────────────┐
       │   STAGE 6   │              │   STAGE 7   │
       │   Deploy    │──(Approval)─>│   Deploy    │
       │   Staging   │              │  Production │
       └─────────────┘              └─────────────┘
                │                              │
                ▼                              ▼
       ┌─────────────┐              ┌─────────────┐
       │  K8s/ECS    │              │  K8s/ECS    │
       │  Staging    │              │ Production  │
       └─────────────┘              └─────────────┘
```

## ✨ Features

### **Pipeline Capabilities**
- **Declarative Pipeline**: Jenkins pipeline-as-code with version control
- **Multi-Stage Build**: Parallel execution for faster builds
- **Docker Integration**: Containerized builds and deployments
- **Automated Testing**: Unit, integration, and E2E tests
- **Security Scanning**: Container vulnerability scanning (Trivy), SAST, dependency checks
- **Quality Gates**: SonarQube code quality analysis
- **Multi-Environment**: Staged deployments (dev → staging → production)
- **Rollback Capability**: Automated rollback on deployment failures
- **Notifications**: Slack/Email notifications for pipeline status

### **DevOps Best Practices**
- Infrastructure as Code for Jenkins configuration
- Secrets management with Jenkins credentials
- Build artifact versioning and tagging
- Health checks and smoke tests
- Deployment strategies (blue-green, canary)

## 📁 Project Structure

```
jenkins-cicd-pipeline/
├── Jenkinsfile                    # Main pipeline definition
├── Jenkinsfile.multibranch        # Multi-branch pipeline config
├── jenkins/
│   ├── docker-compose.yml         # Local Jenkins setup
│   ├── Dockerfile                 # Custom Jenkins image
│   ├── plugins.txt                # Jenkins plugin list
│   └── casc/
│       └── jenkins.yaml           # Configuration as Code
├── app/
│   ├── src/                       # Sample Node.js microservice
│   │   ├── index.js
│   │   ├── app.js
│   │   └── routes/
│   ├── tests/
│   │   ├── unit/
│   │   └── integration/
│   ├── package.json
│   ├── Dockerfile
│   └── .dockerignore
├── k8s/
│   ├── staging/
│   │   ├── deployment.yaml
│   │   └── service.yaml
│   └── production/
│       ├── deployment.yaml
│       └── service.yaml
├── scripts/
│   ├── run-tests.sh
│   ├── security-scan.sh
│   └── deploy.sh
├── .github/
│   └── workflows/
│       └── ci.yml                 # GitHub Actions (alternative)
├── .gitignore
├── LICENSE
└── README.md
```

## 🚀 Prerequisites

### Required Tools
- **Docker** >= 20.10
- **Docker Compose** >= 2.0
- **Git** >= 2.30
- **kubectl** (for Kubernetes deployments)
- **AWS CLI** or **Azure CLI** (for cloud deployments)

### Optional Tools
- Node.js >= 18 (for local development)
- SonarQube server
- Trivy scanner

## 📦 Quick Start

### 1. Local Jenkins Setup

```bash
# Clone the repository
git clone https://github.com/yourusername/jenkins-cicd-pipeline.git
cd jenkins-cicd-pipeline

# Start Jenkins with Docker Compose
cd jenkins
docker-compose up -d

# Get initial admin password
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

# Access Jenkins at http://localhost:8080
```

### 2. Configure Jenkins

```bash
# Jenkins is pre-configured with:
# - Required plugins (Git, Docker, Kubernetes, Pipeline)
# - Pipeline job pointing to this repository
# - Credentials for Docker Hub, GitHub, AWS/K8s

# Manual steps:
# 1. Install suggested plugins
# 2. Create admin user
# 3. Configure GitHub webhook
# 4. Add credentials (GitHub token, Docker Hub, cloud provider)
```

### 3. Set Up GitHub Webhook

```bash
# In your GitHub repository:
# Settings → Webhooks → Add webhook

Payload URL: http://your-jenkins-url/github-webhook/
Content type: application/json
Events: Push events, Pull requests
```

### 4. Run Pipeline

```bash
# Commit and push code
git add .
git commit -m "Trigger pipeline"
git push origin main

# Pipeline automatically starts via webhook
# Monitor at: http://localhost:8080/job/your-pipeline/
```

## 💻 Usage Examples

### Manual Pipeline Trigger

```bash
# From Jenkins UI:
# 1. Navigate to your pipeline job
# 2. Click "Build Now"
# 3. Monitor "Console Output"
```

### Pipeline with Parameters

```groovy
// Jenkinsfile supports parameters:
parameters {
    choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'prod'])
    string(name: 'VERSION', defaultValue: 'latest')
    booleanParam(name: 'RUN_TESTS', defaultValue: true)
}
```

```bash
# Trigger with parameters:
curl -X POST http://jenkins-url/job/pipeline/buildWithParameters \
  --user admin:token \
  --data ENVIRONMENT=staging \
  --data VERSION=v1.2.3
```

### Multi-Branch Pipeline

```bash
# Automatically creates pipelines for:
# - Feature branches (feature/*)
# - Pull requests
# - Main/master branch

# Different deployment strategies per branch:
# - feature/* → Deploy to dev
# - develop → Deploy to staging
# - main → Deploy to production (with approval)
```

## 🔧 Configuration

### Jenkins Credentials Setup

```bash
# Add these credentials in Jenkins:

1. GitHub Token (ID: github-token)
   - Kind: Secret text
   - Scope: Global

2. Docker Hub (ID: docker-credentials)
   - Kind: Username with password

3. Kubernetes Config (ID: kubeconfig)
   - Kind: Secret file

4. AWS Credentials (ID: aws-credentials)
   - Kind: AWS Credentials
```

### Environment Variables

```bash
# Set in Jenkins global configuration or Jenkinsfile

DOCKER_REGISTRY=docker.io
IMAGE_NAME=myorg/myapp
KUBE_NAMESPACE_STAGING=staging
KUBE_NAMESPACE_PROD=production
SONAR_URL=http://sonarqube:9000
```

### Pipeline Customization

Edit `Jenkinsfile` to modify:

```groovy
// Change Node.js version
docker {
    image 'node:18-alpine'
}

// Add custom test commands
sh 'npm run test:custom'

// Modify deployment targets
sh 'kubectl apply -f k8s/custom-env/'
```

## 🔐 Security Best Practices

### 1. Container Security Scanning

```bash
# Trivy scans for:
# - CVEs in base images
# - Outdated packages
# - Misconfigurations

# Results block pipeline if HIGH/CRITICAL found
```

### 2. Secrets Management

- Never commit credentials to Git
- Use Jenkins Credentials Provider
- Rotate tokens regularly
- Use HashiCorp Vault or AWS Secrets Manager for production

### 3. Code Quality Gates

```bash
# SonarQube quality gates enforce:
# - Code coverage > 80%
# - No critical bugs
# - Security hotspot review
# - Technical debt ratio < 5%
```

## 📊 Monitoring & Notifications

### Slack Integration

```groovy
// In Jenkinsfile:
post {
    success {
        slackSend(color: 'good', message: "Deployment successful: ${env.BUILD_URL}")
    }
    failure {
        slackSend(color: 'danger', message: "Build failed: ${env.BUILD_URL}")
    }
}
```

### Email Notifications

```groovy
post {
    always {
        emailext(
            subject: "Pipeline ${currentBuild.result}: ${env.JOB_NAME}",
            body: "Check console output at ${env.BUILD_URL}",
            to: "devops-team@company.com"
        )
    }
}
```

## 🐛 Troubleshooting

### Issue: Pipeline Fails at Docker Build

```bash
Error: Cannot connect to Docker daemon
```

**Solution**: Ensure Jenkins has Docker socket access
```bash
# In docker-compose.yml, verify:
volumes:
  - /var/run/docker.sock:/var/run/docker.sock
```

### Issue: Kubernetes Deployment Fails

```bash
Error: Unable to connect to cluster
```

**Solution**: Verify kubeconfig credentials
```bash
kubectl config view
kubectl get nodes

# Re-add credential in Jenkins if needed
```

### Issue: Tests Failing in Pipeline

**Solution**: Check test logs and environment
```bash
# SSH into Jenkins container
docker exec -it jenkins bash

# Run tests manually
npm test

# Check environment variables
env | grep NODE
```

### Issue: Webhook Not Triggering

**Solution**: Verify webhook configuration
```bash
# Test webhook from GitHub settings
# Check Jenkins system log: Manage Jenkins → System Log

# Ensure Jenkins is publicly accessible or use ngrok for local testing
ngrok http 8080
```

## 🔄 Pipeline Stages Explained

### Stage 1: Checkout
- Clone repository from GitHub
- Checkout specific branch/commit
- Initialize workspace

### Stage 2: Build
- Install dependencies
- Build Docker image
- Tag with version and commit SHA
- Push to Docker registry

### Stage 3: Test
- Run unit tests with coverage
- Execute integration tests
- Generate test reports
- Archive artifacts

### Stage 4: Security Scan
- Trivy vulnerability scanning
- OWASP dependency check
- SAST with SonarQube
- License compliance check

### Stage 5: Quality Gates
- Code coverage validation
- SonarQube quality gate
- Performance benchmarks
- Code complexity analysis

### Stage 6: Deploy Staging
- Deploy to staging environment
- Run smoke tests
- Health check validation
- Integration testing

### Stage 7: Deploy Production
- Manual approval required
- Blue-green deployment
- Canary rollout (progressive)
- Automated rollback on failure

## 📈 Performance Optimizations

- **Parallel Stages**: Run tests and scans concurrently
- **Docker Layer Caching**: Faster image builds
- **Artifact Reuse**: Share build artifacts between stages
- **Workspace Cleanup**: Automatic cleanup of old builds
- **Build Agents**: Distribute load across multiple agents

## 📚 Additional Resources

- [Jenkins Pipeline Documentation](https://www.jenkins.io/doc/book/pipeline/)
- [Docker Best Practices](https://docs.docker.com/develop/dev-best-practices/)
- [Kubernetes Deployment Strategies](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [OWASP DevSecOps Guideline](https://owasp.org/www-project-devsecops-guideline/)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**DevOps Portfolio Project**

Demonstrating enterprise-grade CI/CD practices with 7+ years of experience in:
- Jenkins pipeline architecture and optimization
- Container orchestration and deployment automation
- Security integration in DevOps workflows
- Multi-cloud deployment strategies

---

*This is a portfolio project showcasing production-ready CI/CD implementation. For professional inquiries, please connect on [LinkedIn](https://www.linkedin.com/in/yourprofile).*

**⭐ If you found this helpful, please star the repository!**
