# 🚀 AI Jenkins CI/CD Failure Analyzer

> AI-powered DevSecOps pipeline for intelligent failure analysis, automated security checks, Kubernetes deployments and actionable incident notifications.

![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-D24939?logo=jenkins)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes)
![Ollama](https://img.shields.io/badge/Ollama-Local%20AI-black)
![Node.js](https://img.shields.io/badge/Node.js-Application-339933?logo=nodedotjs)
![DevSecOps](https://img.shields.io/badge/DevSecOps-Security-blue)

## 📖 Project Overview

This project combines Jenkins CI/CD with local AI inference to help engineers understand pipeline failures, identify probable root causes and receive remediation recommendations. Ollama runs TinyLlama inside Kubernetes, enabling AI-assisted analysis without requiring a hosted LLM API.

## 🏗️ Architecture

![AI Jenkins CI/CD Architecture](Architucture/Architecture.png)

## 📸 Project Screenshot

![Project Execution Screenshot](Architucture/Screenshot%202026-11-29%20182002.png)

## ✨ Key Features

- 🔄 Jenkins-based CI/CD automation
- 🧠 AI-assisted pipeline failure analysis using Ollama and TinyLlama
- 🔍 Probable root cause identification and remediation recommendations
- 📦 Container image builds with Kaniko
- 🛡️ Container vulnerability scanning with Trivy
- ☸️ Kubernetes-based application deployment
- 📊 Prometheus and Grafana monitoring
- 🔔 Slack incident notifications
- 🔐 Local AI inference without a hosted AI API key

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Jenkins | CI/CD orchestration |
| Node.js / npm | Application runtime and dependency management |
| Docker | Container packaging |
| Kaniko | Container image builds |
| Trivy | Vulnerability scanning |
| Kubernetes | Workload orchestration |
| Ollama | Local LLM inference API |
| TinyLlama | AI-assisted log analysis |
| Prometheus | Metrics collection |
| Grafana | Monitoring dashboards |
| Slack | Incident notifications |
| GitHub | Source code management |

## 🔄 Intended CI/CD Workflow

```mermaid
flowchart TD
    A[GitHub Repository] --> B[Jenkins Pipeline]
    B --> C[Install Dependencies and Test]
    C --> D[Kaniko Image Build]
    D --> E[Trivy Security Scan]
    E --> F[Kubernetes Deployment]
    C -->|Failure| G[Collect Failure Logs]
    D -->|Failure| G
    E -->|Failure| G
    F -->|Failure| G
    G --> H[Ollama API]
    H --> I[TinyLlama AI Analysis]
    I --> J[Probable Root Cause and Recommendations]
    J --> K[Slack Notification]
    F --> L[Prometheus]
    L --> M[Grafana]
```

## ⚙️ Getting Started

### 1. Prerequisites

- Git, Node.js and npm
- Running Kubernetes cluster and configured kubectl
- Jenkins with appropriate build and deployment permissions
- Container registry access
- Ollama with TinyLlama installed
- Slack incoming webhook

### 2. Clone the Repository

```bash
git clone https://github.com/abhisheksaste31-source/AI-Jenkins-cicd-failure-analyzer.git
cd AI-Jenkins-cicd-failure-analyzer
```

### 3. Install and Test Application Dependencies

```bash
cd app
npm install
npm audit
npm test
npm run
```

Review security findings and available application scripts before deploying.

### 4. Verify Kubernetes Resources

```bash
kubectl get pods,svc -n ai-cicd
```

### 5. Test Ollama AI Connectivity

With the Ollama service and TinyLlama model already available in the `ai-cicd` namespace:

```bash
kubectl run ollama-test \
  -n ai-cicd --rm -it --restart=Never \
  --image=curlimages/curl \
  -- curl -sS http://ollama:11434/api/generate \
  -H 'Content-Type: application/json' \
  -d '{"model":"tinyllama","prompt":"Jenkins failed: docker: command not found. Explain the probable cause and solution.","stream":false,"options":{"num_ctx":1024,"num_predict":150,"temperature":0.2}}'
```

### 6. Configure Slack Notifications

Create an incoming webhook at [Slack API](https://api.slack.com/apps). Store the URL securely in Jenkins Credentials or a Kubernetes Secret.

```bash
curl -X POST -H 'Content-Type: application/json' \
  --data '{"text":"AI CI/CD notification test"}' \
  "$SLACK_WEBHOOK_URL"
```

### 7. Configure Jenkins

Connect Jenkins to this repository, configure registry credentials and Kubernetes access, and use the repository's pipeline configuration. Validate each stage and test the failure-notification path before production use.

## 🧠 Example AI Failure Analysis

| Field | Illustrative result |
|---|---|
| Failed stage | Container build |
| Error | `docker: command not found` |
| Probable root cause | Docker CLI is unavailable in the build environment |
| Recommendation | Check agent tooling or use the configured Kaniko build stage |

AI-generated recommendations should be reviewed by an engineer before remediation.

## 🔐 Security Best Practices

- Never commit webhook URLs, tokens or registry credentials.
- Use least-privilege Kubernetes RBAC and Jenkins credentials.
- Scan dependencies and container images before deployment.
- Redact sensitive information from logs before AI analysis or Slack delivery.
- Keep Ollama internal to the cluster unless authenticated access is configured.

## 📊 Validation Status

Ollama API connectivity and TinyLlama inference were successfully tested from a temporary Kubernetes pod. Application dependencies were installed successfully. Full pipeline execution, security remediation, monitoring and Slack integration should be independently validated.

## 🎯 Future Enhancements

- Historical incident analysis and failure classification
- Retrieval-augmented generation using operational runbooks
- Human-approved automated remediation
- Incident severity classification and alert deduplication
- AI response quality and latency monitoring

## 👨‍💻 Author

**Abhishek Saste** — Cloud & DevOps Enthusiast

- 💻 [GitHub](https://github.com/abhisheksaste31-source)
- 💼 [LinkedIn](https://www.linkedin.com/) — replace with your personal profile URL
- 📂 [Project Repository](https://github.com/abhisheksaste31-source/AI-Jenkins-cicd-failure-analyzer)

---

⭐ If you find this project useful, consider starring the repository.

**Built with a focus on DevOps, DevSecOps, AIOps and Site Reliability Engineering.**
