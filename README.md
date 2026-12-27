# DevShield

**Secure Hybrid Cloud Internal Developer Platform with Integrated DevSecOps Automation**

> Build Secure. Deploy Automatically. Govern Continuously.

## Project Objective

DevShield is a secure, hybrid-cloud Internal Developer Platform (IDP) designed to simplify application development and deployment through centralized self-service capabilities and integrated DevSecOps automation.

The platform automates code quality analysis, security scanning, infrastructure provisioning, containerization, and secure application deployment.

It aims to reduce manual DevOps effort, identify security vulnerabilities early, enforce deployment policies, and provide a standardized software delivery workflow.

## Architecture and Technology Stack

| Component | Technology |
|---|---|
| Developer Portal | Backstage |
| Backend | Python FastAPI |
| Database | PostgreSQL |
| Identity and Access Management | Keycloak |
| CI/CD | Jenkins |
| Containerization | Docker |
| Infrastructure as Code | Terraform |
| Container Orchestration | K3s |
| GitOps | Argo CD |
| Policy Enforcement | Kyverno |
| Secrets Management | HashiCorp Vault |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Cloud Backup | AWS S3 |

## Deployment Model

**Hybrid Cloud Architecture**

- **Primary Infrastructure:** Local Debian virtual machines running inside Oracle VirtualBox.
- **Secondary Cloud Infrastructure:** AWS services, initially AWS S3 for encrypted offsite backups.
- **Container Orchestration:** K3s running locally.
- **Source Control:** GitHub.

## Application Architecture

DevShield follows a **Modular Monolith Architecture**.

The FastAPI backend is organized into independent functional modules within a single application rather than being divided into microservices.

Planned modules include:

- Authentication and authorization
- Project management
- Developer self-service
- CI/CD integration
- Security scanning
- Deployment management
- Infrastructure provisioning
- Audit logging

## DevSecOps Workflow

1. Developers push application code to GitHub.
2. Jenkins triggers the CI pipeline.
3. Automated code quality and security scans execute.
4. Docker images are built and scanned.
5. Approved images are pushed to GitHub Container Registry.
6. Jenkins updates the GitOps repository.
7. Argo CD deploys approved configurations to K3s.
8. Kyverno enforces Kubernetes admission policies.
9. Prometheus and Grafana provide monitoring and visibility.

## Project Goals

- Implement a centralized developer self-service platform.
- Automate security and code quality checks.
- Implement secure container build and deployment workflows.
- Apply infrastructure as code principles.
- Enforce Kubernetes security policies.
- Integrate centralized secrets management.
- Implement monitoring and encrypted cloud backups.

## Project Status

**Status:** Under Development

The platform is being implemented incrementally, beginning with the Debian-based VirtualBox infrastructure and GitHub source control integration.

## Application Architecture Principle

**Modular Monolith — Not Microservices.**
DevShield automatic CI test
