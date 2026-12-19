# Hi, I'm Debjit 👋

### Backend Developer | Node.js · C# / .NET | Microsoft Azure

I design and build APIs and backend services with **Node.js** and **C#/.NET**, then ship them to **Microsoft Azure** through automated, secure and repeatable pipelines. I turn manual, error-prone processes into reliable, scalable solutions.

---

## 🛠️ What I Do

- **Backend Development**: REST APIs with Node.js and Express, C#/.NET services, and MongoDB and MySQL data layers
- **Cloud on Azure**: Container Apps, Web Apps, Function Apps, Application Insights, Azure OpenAI and AI Foundry
- **Infrastructure as Code**: repeatable environments provisioned with Bicep
- **CI/CD Automation**: Azure DevOps pipelines that build, test, scan and deploy with minimal manual effort
- **DevSecOps**: Trivy container image vulnerability scanning with emailed reports, and SonarQube code quality gates
- **Scalability**: event-driven autoscaling with KEDA (HTTP and Service Bus triggers)
- **Containerization**: Dockerized services deployed to Azure

---

## 🧰 Tech Stack

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Bicep](https://img.shields.io/badge/Bicep-0089D6?style=for-the-badge&logo=microsoftazure&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge&logo=aqua&logoColor=white)
![SendGrid](https://img.shields.io/badge/SendGrid-1A82E2?style=for-the-badge&logo=twilio&logoColor=white)

---

## 🚀 CI/CD: Deployment Made Easy

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=0078D4&center=true&vCenter=true&width=700&lines=Commit+%E2%86%92+Build+%E2%86%92+Test+%E2%86%92+Scan+%E2%86%92+Deploy;Every+test+runs+automatically+on+every+build;Quality+reports+generated+without+manual+effort;One+standard+pipeline+for+Web%2C+API+and+Function+Apps" alt="CI/CD animated banner" />
</p>

One standardized Azure DevOps pipeline approach covers every workload. Each build runs the full automated test suite and publishes a test and coverage report, so quality is visible on every commit.

### 📊 Workload Overview

| Workload | 🔨 Build & Package | 🧪 Automated Testing | 📑 Reports Generated | 🚢 Deployment |
|:--|:--|:--|:--|:--|
| 🌐 **Azure Web Apps** | Install dependencies, build front-end and web applications | Unit and component tests run on every build | Test results and code coverage published to the pipeline | Deployed to the target environment with approval gates |
| ⚙️ **Azure API Apps** | Build the API, containerize with Docker | Unit and integration tests, plus SonarQube quality analysis | Test results, code coverage and quality gate status | Container image scanned with Trivy, then released |
| ⚡ **Azure Function Apps** | Package serverless functions | Unit tests for function logic run before packaging | Test results and code coverage published to the pipeline | Deployed using the same consistent flow |

### 🔄 Pipeline Flow

```mermaid
flowchart LR
    A[💻 Commit / PR] --> B[🔨 Build]
    B --> C[🧪 Run All Test Cases]
    C --> D[📑 Test & Coverage Report]
    D --> E[🔍 SonarQube + Trivy Scan]
    E --> F[📧 SendGrid Email Report]
    F --> G{✅ Passed?}
    G -- Yes --> H[🚢 Deploy DEV → SQA → UAT → PRD]
    G -- No --> I[❌ Stop & Notify Team]
```

### ✅ What Every Pipeline Run Delivers

| Stage | What happens | Outcome |
|:--|:--|:--|
| 🧪 **Test** | All unit and integration test cases run automatically | Pass / fail result for every test |
| 📑 **Report** | Test results and code coverage are generated and published in Azure DevOps | One place to review quality per build |
| 🔐 **Scan** | Trivy checks container image dependencies for vulnerabilities | Passed / Failed security status |
| 📧 **Notify** | SendGrid emails the scan and test summary to the team | No need to open pipeline logs |
| 🚦 **Gate** | Failed tests or scans stop the release | Only verified builds reach deployment |

### 🏅 Pipeline Highlights

- Multi-environment promotion: **DEV → SQA → UAT → PRD**
- Approval gates before higher environments
- Automated test execution with published **test and code coverage reports**
- Trivy image scanning and SonarQube analysis built into the build stage
- Automated result emails through SendGrid
- Infrastructure provisioned with Bicep, so environments stay consistent
- Build-number-based rollback for fast, safe recovery
- Reusable YAML templates, so a new service can onboard quickly

<p align="center">
  <img src="https://img.shields.io/badge/Tests-Automated-success?style=for-the-badge&logo=azuredevops&logoColor=white" />
  <img src="https://img.shields.io/badge/Coverage-Reported-0078D4?style=for-the-badge&logo=azuredevops&logoColor=white" />
  <img src="https://img.shields.io/badge/Trivy-Scanned-1904DA?style=for-the-badge&logo=aqua&logoColor=white" />
  <img src="https://img.shields.io/badge/Reports-Emailed-1A82E2?style=for-the-badge&logo=twilio&logoColor=white" />
</p>

---

## 🔐 Container Image Security Scanning (Trivy + SendGrid)

Every container image is scanned for vulnerabilities before it moves forward in the pipeline.

1. **Build** the Docker image in the Azure DevOps pipeline.
2. **Scan** the image with **Trivy**, checking OS packages and application dependencies for known vulnerabilities (CVEs).
3. **Evaluate** the result against the defined severity thresholds and mark the scan as **Passed** or **Failed**.
4. **Notify** the team by email through **SendGrid** once the scan completes, with the status (Success / Passed / Failed) and the scan report.
5. **Gate** the release: only images that pass the scan continue to deployment.

This gives the team immediate visibility into the security posture of every image, without anyone having to open the pipeline logs.

---

## 🏗️ Currently Working On: Standardizing Azure Deployments

I'm building a standard, reusable approach so every Azure resource and every pipeline is deployed the same way, regardless of the team or project.

**Standard Azure resource provisioning (Bicep)**

- Reusable Bicep modules for common resources: Resource Groups, Web Apps, Function Apps, Container Apps, Application Insights, Azure OpenAI and AI Foundry
- One parameter file per environment (`dev`, `sqa`, `uat`, `prd`), so the same template deploys everywhere with only the values changing
- Consistent naming conventions, tagging and region standards across all resources
- Secrets and environment settings managed through Key Vault and variable groups, not hard-coded values

**Standard CI/CD with Azure DevOps Pipelines**

- A shared library of YAML templates for build, test, scan and deploy, so a new service onboards by referencing the templates instead of writing a pipeline from scratch
- The same stage layout for every workload: **Build → Test → Scan → Deploy DEV → SQA → UAT → PRD**
- Quality and security gates on every build: automated tests, SonarQube analysis and Trivy scanning, with results emailed via SendGrid
- Approval checks and environment protections before UAT and production
- Pull request validation pipelines to catch issues before merge
- Build-number-based rollback, documented in a release and rollback runbook

**Goal:** a new Web App, API or Function App goes from repository to a secured, monitored Azure environment in a predictable, repeatable way, with no manual portal steps.

---

## 🧩 How I Work

1. **Understand the problem**: identify what is slow, risky or manual.
2. **Design the solution**: clean APIs, clear data models and simple architecture.
3. **Automate**: CI/CD and Infrastructure as Code instead of manual steps.
4. **Secure**: security scanning, quality gates, approvals and rollback plans.
5. **Document**: runbooks and guides so the whole team can operate it.

---

## 🎓 Certifications

| Certification | Status |
|---------------|--------|
| AZ-900: Microsoft Azure Fundamentals | ✅ Completed |
| DP-900: Microsoft Azure Data Fundamentals | ✅ Completed |
| AI-900: Microsoft Azure AI Fundamentals | ✅ Completed |
| GH-900: GitHub Foundations | ✅ Completed |
| SC-900: Security, Compliance, and Identity Fundamentals | 📚 In progress |

---

## 🌱 Also Learning

- Preparing for **SC-900** (Security, Compliance, and Identity Fundamentals)
- Going deeper on **Node.js** backend architecture and API design
- Exploring **AI on Azure** and how to deploy it safely

---

> *"Good engineering is making the hard thing boring and repeatable."*
