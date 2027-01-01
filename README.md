<div align="center">
  <img src="assets/logo.png" width="200" alt="SROA Logo">
  <h1>🌾 SROA: Smart Rural Operations Agent</h1>
  <p><b>An Advanced AI-Driven Agriculture Assistant Platform</b></p>
  <p>
    <a href="https://skillicons.dev">
      <img src="https://skillicons.dev/icons?i=react,vite,ts,tailwind,fastapi,python,postgres,redis,kafka,docker,kubernetes,terraform,githubactions" alt="Tech Stack" />
    </a>
  </p>

  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
  [![DevSecOps Pipeline](https://github.com/Kanhaiya-Tiwari/Smart-Rural-Operations-Agent/actions/workflows/devsecops-pipeline.yml/badge.svg)](https://github.com/Kanhaiya-Tiwari/Smart-Rural-Operations-Agent/actions)
  [![Infrastructure: Terraform](https://img.shields.io/badge/Infrastructure-Terraform-623CE4.svg?logo=terraform)](https://www.terraform.io/)
  [![Orchestration: Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5.svg?logo=kubernetes)](https://kubernetes.io/)
  [![Continuous Delivery: ArgoCD](https://img.shields.io/badge/CD-ArgoCD-EF7B4D.svg?logo=argo)](https://argoproj.github.io/cd/)
</div>
---
## 📖 Overview

**SROA (Smart Rural Operations Agent)** is a cutting-edge, full-stack microservices platform designed to bridge the gap between advanced technology and rural agriculture. By combining **Real-time Data Aggregation**, **Generative AI**, and **Cloud-Native Infrastructure**, SROA provides farmers with actionable insights, risk assessments, and market intelligence.

This project serves as a comprehensive demonstration of modern software engineering, featuring a robust **DevSecOps** pipeline, **Infrastructure as Code (IaC)**, and **GitOps** deployment strategies.

> Daily operational note: automated maintenance check completed on 2026-12-31. The project remains verified, readable, and safe for daily use.

---
## 🛠️ How it Works: Functional Journey

SROA is not just a dashboard; it's an intelligent ecosystem:


1.  **User Onboarding**: Farmers register and set up a **Location-Aware Profile**, specifying their primary crops and notification preferences.
2.  **Data Ingestion**: The system pulls live data from **OpenWeather** (for meteorological tracking) and **AGMARKNET** (for real-time Mandi price monitoring).
3.  **AI Intelligence (The Agent)**: An AI Agent service using **Google Gemini**, with **OpenRouter** as a fallback when configured, analyzes the combined weather and market data. It provides personalized crop recommendations, risk warnings (e.g., impending frost or price drops), and harvest timing advice.
4.  **Notification Engine**: Insights are pushed through a **Kafka-backed** notification service, ensuring farmers receive critical alerts in real-time.
5.  **Stunning UI**: A mobile-first React frontend built with **Vite**, **Tailwind CSS**, and **Framer Motion** ensures the data is accessible and easy to understand.

---

## 🏗️ Technical Architecture

```mermaid
graph LR
    subgraph "Frontend Layer"
        UI[React/Vite Dashboard]
    end
    
    subgraph "API Gateway"
        Ingress[Nginx Ingress]
    end
    subgraph "Microservices Cluster (FastAPI)"
        Auth[Auth Service]
        Profile[Profile Service]
        Weather[Weather Service]
        Market[Market Service]
        Agent[AI Agent Service]
        Notify[Notification Service]
    end
    
    subgraph "Data & AI"
        DB[(PostgreSQL)]
        Cache[(Redis)]
        MQ[(Kafka)]
        LLM[Gemini / OpenRouter]
    end
    
    UI --> Ingress
    Ingress --> Auth & Profile & Weather & Market & Agent & Notify
    Auth --> DB
    Profile --> DB
    Weather --> Cache
    Market --> Cache
    Agent --> LLM
    Notify --> MQ
```
---

## 🧰 Technology Stack

-   **Frontend**: React 18, Vite 5, TypeScript, Tailwind CSS, Framer Motion, TanStack Query.
-   **Backend**: Python 3.11, FastAPI (Microservices).
-   **Database**: PostgreSQL (Relational), Redis (Caching).
-   **Messaging**: Apache Kafka (Event-driven architecture).
-   **AI Providers**: Google Gemini and OpenRouter (configured via API keys).
-   **DevOps & Cloud**:
    -   **Containerization**: Docker & Docker Compose.
    -   **Infrastructure**: AWS EKS (Elastic Kubernetes Service), VPC, IAM.
    -   **IaC**: Terraform (Modular design).
    -   **CI/CD**: GitHub Actions (9-stage DevSecOps Pipeline).
    -   **GitOps**: ArgoCD (App-of-Apps pattern).
    -   **Security**: Snyk, Trivy, Gitleaks, Bandit, OWASP ZAP.

---
## 🚀 Getting Started

### 1. Local Development (Docker Compose)
Ideal for testing features and UI changes locally. not for production frienly

```bash
# Clone the repository
git clone https://github.com/Kanhaiya-Tiwari/Smart-Rural-Operations-Agent.git
cd Smart-Rural-Operations-Agent

# Setup Environment Variables
cp backend/.env.example backend/.env
# Edit backend/.env to set OPENWEATHER_API_KEY and AGMARKNET_API_KEY
# for live data, and GEMINI_API_KEY for AI features. You can also add
# OPENROUTER_API_KEY as an AI fallback. Keep these values private.

# Spin up the stack
docker compose up -d --build

# Optional: run the Vite frontend locally for development.
# Stop the Compose frontend first because both use port 8080.
docker compose stop frontend
npm install
npm run dev
```
### 2. Cloud Deployment (AWS EKS with Terraform)
This project is designed to be deployed to a production-grade EKS cluster.

#### **A. Provision Infrastructure**
Navigate to the Terraform directory and apply the configuration:
```bash
cd infra/terraform
terraform init
terraform plan
terraform apply
```
*This will create a VPC, EKS Cluster, OIDC providers, and necessary IAM roles.*

#### **B. Configure Access**
```bash
aws eks update-kubeconfig --region <your-region> --name <cluster-name>
```

#### **C. Deploy with GitOps (ArgoCD)**
Install ArgoCD and apply the bootstrap manifest:
kubectl apply -f infra/argocd/app-of-apps.yaml
ArgoCD will automatically synchronize the state of the cluster with the manifests in `infra/k8s/`, deploying all databases, microservices, and networking resources.

---

## 🛡️ CI/CD & DevSecOps
The pipeline workflow on this branch is configured for pushes to `kanha`, not `main`. Check the workflow on the target branch for its active triggers. The pipeline includes:
1.  **SAST**: Bandit (Python), Gitleaks (Secrets), Shellcheck (Scripts).
2.  **SCA**: Snyk dependency scanning.
3.  **Container Security**: Hadolint (Dockerfile) & Trivy (Image scanning).
4.  **DAST**: OWASP ZAP automated web scanning.
5.  **Automated Deployment**: Seamless push to Amazon ECR and GitOps synchronization.

---

## 🖼️ Gallery & Screenshots

<div align="center">
  <table>
    <tr>
      <td><img src="assets/screenshots/sroa_screenshot_2.png" width="300"><br>Real-time Weather</td>
      <td><img src="assets/screenshots/sroa_screenshot_3.png" width="300"><br>Mandi Price Tracker</td>
    </tr>
    <tr>
      <td><img src="assets/screenshots/sroa_screenshot_4.png" width="300"><br>AI Crop Analysis</td>
      <td><img src="assets/screenshots/sroa_screenshot_5.png" width="300"><br>Risk Notifications</td>
      <td><img src="assets/screenshots/sroa_screenshot_6.png" width="300"><br>User Profile Management</td>
    </tr>
    <tr>
      <td><img src="assets/screenshots/sroa_screenshot_7.png" width="300"><br>Infrastructure Health</td>
      <td><img src="assets/screenshots/sroa_screenshot_9.png" width="300"><br>ArgoCD GitOps</td>
    </tr>
    <tr>
      <td><img src="assets/screenshots/sroa_screenshot_12.png" width="300"><br>Mobile Responsive View</td>
    </tr>
  </table>
</div>
---
## 📜 License
Licensed under the [MIT License](LICENSE).

## 👨‍💻 Developed By
**Kanhaiya Tiwari** - *DevOps & Cloud Engineer*  
[GitHub](https://github.com/Kanhaiya-Tiwari) | [Portfolio](https://info.buildwithkanha.shop) | [other project](https://devtrackr.buildwithkanha.shop)
