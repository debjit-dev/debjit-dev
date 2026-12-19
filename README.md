# Hi, I'm Debjit 👋

### Backend Developer | Node.js · C# / .NET | Microsoft Azure

I design and build APIs and backend services with **Node.js** and **C#/.NET**, then ship them to **Microsoft Azure** through automated, secure and repeatable pipelines. I turn manual, error-prone processes into reliable, scalable solutions.

---

## 🛠️ What I Do

- **Backend Development**: REST APIs with Node.js and Express, C#/.NET services, and MongoDB and MySQL data layers
- **Cloud on Azure**: Container Apps, Web Apps, Function Apps, Application Insights, Azure OpenAI and AI Foundry
- **Infrastructure as Code**: repeatable environments provisioned with Bicep
- **CI/CD Automation**: Azure DevOps pipelines that build, test, scan and deploy Web, API, Function and Container Apps with minimal manual effort
- **DevSecOps**: Trivy container image vulnerability scanning with emailed reports, and SonarQube code quality gates
- **Email Automation**: Gmail-based contact request emails sent in a standard, professional template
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
![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)

---

## 🚀 CI/CD: Deployment Made Easy

<p align="center">
  <strong>Commit → Build → Test → Scan → Deploy</strong><br />
  <strong>Every test runs automatically on every build</strong><br />
  <strong>One standard pipeline for Web, API, Function and Container Apps</strong>
</p>

One standard Azure DevOps pipeline approach covers every workload: Web Apps, API Apps, Function Apps and Container Apps. Each build runs all test cases and publishes a test and coverage report.

| Workload | Build & Test | Scan & Deploy |
|:--|:--|:--|
| 🌐 **Azure Web Apps** | Build the app, run unit tests, publish test and coverage reports | Deploy with approval gates |
| ⚙️ **Azure API Apps** | Build, run unit and integration tests, SonarQube analysis | Trivy image scan with result emailed via SendGrid, then release after the scan passes |
| ⚡ **Azure Function Apps** | Package functions, run unit tests, publish test and coverage reports | Deploy with the same flow |
| 🐳 **Azure Container Apps** | Build the Docker image, run unit tests | Trivy dependency vulnerability scan with Passed / Failed result emailed via SendGrid, then deploy after the scan passes |

### 🏅 Pipeline Highlights

- Multi-environment promotion: **DEV → SQA → UAT → PRD**
- Approval gates before higher environments
- Automated tests with test and code coverage reports
- Trivy image scanning for API and Container Apps, plus SonarQube analysis
- Scan results emailed through SendGrid
- Build-number-based rollback
- Reusable YAML templates for quick onboarding

<p align="center">
  <img src="https://img.shields.io/badge/Tests-Automated-success?style=for-the-badge&logo=azuredevops&logoColor=white" />
  <img src="https://img.shields.io/badge/Coverage-Reported-0078D4?style=for-the-badge&logo=azuredevops&logoColor=white" />
  <img src="https://img.shields.io/badge/Trivy-Scanned-1904DA?style=for-the-badge&logo=aqua&logoColor=white" />
  <img src="https://img.shields.io/badge/Reports-Emailed-1A82E2?style=for-the-badge&logo=twilio&logoColor=white" />
</p>

---

## 🔐 Container Image Security Scanning (Trivy + SendGrid)

Every container image, for both API Apps and Container Apps, is scanned for vulnerabilities before it moves forward in the pipeline.

1. **Build** the Docker image in the Azure DevOps pipeline.
2. **Scan** the image with **Trivy**, checking OS packages and application dependencies for known vulnerabilities (CVEs).
3. **Evaluate** the result against the defined severity thresholds and mark the scan as **Passed** or **Failed**.
4. **Notify** the team by email through **SendGrid** once the scan completes, with the status (Success / Passed / Failed) and the scan report.
5. **Gate** the release: only images that pass the scan continue to deployment.

This gives the team immediate visibility into the security posture of every image, without anyone having to open the pipeline logs.

---

## 📧 Contact Request Emails (Gmail)

I build contact forms that send a clear, professional email through **Gmail** as soon as a user submits a contact request.

- **Instant delivery**: the email is sent automatically when the contact request is submitted
- **Standard, professional template**: a consistent layout with the sender's name, email, subject and message, so every request looks the same and is easy to read
- **Reliable and secure**: mail credentials kept in environment variables, never in the code
- **Reusable**: the same template and sending logic can be dropped into any project

---

## 🏗️ Currently Working On: Standardizing Azure Deployments

I'm building a standard, reusable way to deploy every Azure resource and pipeline the same way, across every team and project.

**Azure resources (Bicep)**

- Reusable Bicep modules for Resource Groups, Web Apps, Function Apps, Container Apps, Application Insights, Azure OpenAI and AI Foundry
- One parameter file per environment (`dev`, `sqa`, `uat`, `prd`), so the same template deploys everywhere with only the values changing
- Consistent naming, tagging and region standards, with secrets kept in Key Vault and variable groups instead of hard-coded values

**CI/CD (Azure DevOps Pipelines)**

- Shared YAML templates for build, test, scan and deploy, so a new service onboards by referencing them instead of writing a pipeline from scratch
- Same stage layout for every workload: **Build → Test → Scan → Deploy DEV → SQA → UAT → PRD**
- Quality and security gates on every build: automated tests, SonarQube and Trivy scanning, with results emailed via SendGrid
- Approval checks before UAT and production, pull request validation before merge, and build-number-based rollback documented in a runbook

**Goal:** a new Web App, API, Function App or Container App goes from repository to a secured, monitored Azure environment in a predictable, repeatable way, with no manual portal steps.

---

## 🧩 How I Work

1. **Understand the problem**: identify what is slow, risky or manual.
2. **Standardize the setup**: reusable Bicep modules and pipeline templates so every service is deployed the same way.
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

## 🎯 Current Focus

- **Node.js backend**: API design, application structure and building scalable, maintainable services
- **Microsoft Azure**: deploying, securing and monitoring applications on Azure
- **SC-900 exam**: preparing for Microsoft Security, Compliance, and Identity Fundamentals

---

> *"Good engineering is making the hard thing boring and repeatable."*
