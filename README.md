# DevOps Internship | AWS & Cloud Engineering

Hands-on cloud engineering and DevOps work completed during my internship at **Zee Outsourcing Solutions Pvt Ltd**.

This repository documents practical implementations, AWS infrastructure, CI/CD automation, containerization, deployment strategies, security practices, monitoring, and technical learning.

My focus is on building a strong foundation in **Cloud Engineering, DevOps, Infrastructure Automation, and Site Reliability Engineering (SRE)** through practical projects.

---

## Featured Projects

### 1. E-Commerce Application – AWS CI/CD & Blue/Green Deployment

An end-to-end AWS deployment project focused on automating application delivery using containerization, CI/CD pipelines, and ECS Blue/Green deployments.

**Key implementations:**
- Automated CI/CD with AWS CodePipeline and CodeBuild.
- Docker image creation and publishing to Amazon ECR.
- Application deployment on Amazon ECS.
- Blue/Green deployments using AWS CodeDeploy.
- Application Load Balancer traffic management.
- PostgreSQL integration using Amazon RDS.
- Infrastructure and container security checks using Terraform, Checkov, Hadolint, and Trivy.
- AWS Config compliance monitoring.
- VPC Flow Logs and CloudWatch monitoring.
- EventBridge and SNS notification integration.
- S3 cross-region replication exercise.

**Project documentation and deployment evidence:**

[Explore E-Commerce CI/CD Project](e-commerce-cicd-blue-green/)

[View Architecture Diagram](e-commerce-cicd-blue-green/architecture/architecture-overview.pdf)

### 2. AWS Production Infrastructure

A separate project containing AWS infrastructure documentation, architecture, and implementation work.

[Explore AWS Production Infrastructure](projects/aws-production-infrastructure/)

---

## Internship Assignments

| Assignment | Description |
|---|---|
| Assignment 01 | Initial AWS internship work and documentation |
| Assignments 02–05 | Earlier practical exercises and learning work |
| Assignment 06 | CI/CD pipeline with ECS Blue/Green deployment |
| Assignment 07 | CI/CD improvements, AWS Config, logging, and monitoring |

Detailed evidence and project files for Assignments 06 and 07 are maintained in the E-Commerce project directory.

---

## Technology Stack

| Area | Technologies |
|---|---|
| Cloud Platform | Amazon Web Services (AWS) |
| CI/CD | CodePipeline, CodeBuild, CodeDeploy |
| Containers | Docker, Amazon ECS |
| Container Registry | Amazon ECR |
| Infrastructure as Code | Terraform |
| Security Scanning | Checkov, Hadolint, Trivy, npm audit |
| Networking | VPC, Security Groups, Application Load Balancer |
| Database | Amazon RDS, PostgreSQL |
| Monitoring | Amazon CloudWatch |
| Logging | VPC Flow Logs, CloudWatch Logs |
| Compliance | AWS Config |
| Notifications | EventBridge, Amazon SNS |
| Storage | Amazon S3 |

---

## Repository Structure

```text
devops-internship/
│
├── Assignment-01/
│
├── e-commerce-cicd-blue-green/
│   ├── architecture/
│   ├── Assignment-06/
│   ├── Assignment-07/
│   ├── docs/
│   └── README.md
│
├── projects/
│   └── aws-production-infrastructure/
│
└── README.md
```

---

## What This Repository Demonstrates

- Practical experience with AWS cloud services.
- Building and maintaining CI/CD workflows.
- Containerizing and deploying applications.
- Implementing Blue/Green deployment strategies.
- Infrastructure validation and security scanning.
- AWS logging, monitoring, and compliance configuration.
- Technical documentation and deployment troubleshooting.

---

## About This Work

This repository reflects practical learning and implementation rather than a collection of theoretical notes.

Some infrastructure components were deployed in a cost-conscious lab environment. Project documentation distinguishes implemented and verified functionality from reference architecture components and exercises that were not tested as full production scenarios.

Credentials, access keys, passwords, private tokens, and company-confidential information are not intentionally included.

---

**Areas of Interest:** Cloud Engineering | DevOps | AWS | Infrastructure as Code | CI/CD | Kubernetes | Site Reliability Engineering
