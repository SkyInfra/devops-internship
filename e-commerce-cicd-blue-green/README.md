# E-Commerce Application – AWS CI/CD with Blue/Green Deployment

A containerized e-commerce application deployed on AWS using an automated CI/CD pipeline, Amazon ECS, and CodeDeploy Blue/Green deployments.

This project demonstrates how to build and improve an AWS deployment workflow with automated build and security checks, container image management, controlled application releases, infrastructure compliance monitoring, centralized logging, and operational alerts.

The implementation was completed as part of the **Zee Outsourcing Solutions DevOps Mentorship Program – Phase 2**.

## Project Overview

The project focuses on automating the deployment of a Dockerized e-commerce application on AWS and adding security and monitoring capabilities to the deployment process.

The application is packaged into a Docker image and stored in Amazon ECR. AWS CodePipeline coordinates the CI/CD workflow, while CodeBuild performs build and validation tasks. AWS CodeDeploy manages Blue/Green deployments to Amazon ECS behind an Application Load Balancer.

The project was subsequently extended with AWS Config, VPC Flow Logs, CloudWatch dashboards and alarms, EventBridge, and Amazon SNS notifications.

### Key Highlights

- Automated CI/CD workflow using AWS CodePipeline and CodeBuild.
- Docker-based application containerization.
- Amazon ECR for container image storage.
- Amazon ECS for running application containers.
- Blue/Green deployment strategy using AWS CodeDeploy.
- Application Load Balancer for routing application traffic.
- Automated infrastructure and container security checks.
- AWS Config rules for resource compliance monitoring.
- VPC Flow Logs for network traffic visibility.
- CloudWatch dashboards and alarms for monitoring.
- EventBridge and SNS integration for compliance notifications.
- Amazon RDS PostgreSQL integration.
- S3 cross-region replication test.

## Architecture

The following diagram represents the main workflow and AWS services used in the implemented project.

```mermaid
flowchart TD
    A["Developer pushes code to GitHub"] --> B["AWS CodePipeline"]

    B --> C["AWS CodeBuild"]
    C --> D["Validation and Security Checks"]

    D --> E["Docker Image Build"]
    E --> F["Amazon ECR"]

    F --> G["AWS CodeDeploy"]
    G --> H["Amazon ECS Cluster"]

    H --> I["Blue Task Set"]
    H --> J["Green Task Set"]

    I --> K["Application Load Balancer"]
    J --> K

    K --> L["E-Commerce Application"]
    L --> M["Amazon RDS PostgreSQL"]

    N["AWS Config"] --> O["EventBridge"]
    O --> P["Amazon SNS Notifications"]

    Q["VPC Flow Logs"] --> R["CloudWatch Logs"]

    S["ECS / ALB / RDS Metrics"] --> T["CloudWatch Dashboard and Alarms"]
```

### CI/CD Deployment Flow

1. Application source code is maintained in GitHub.
2. AWS CodePipeline coordinates the deployment workflow.
3. AWS CodeBuild executes build and validation tasks.
4. Security and quality checks are performed before the container image is built and published.
5. Docker builds the application image.
6. The image is pushed to Amazon ECR.
7. AWS CodeDeploy manages the ECS Blue/Green deployment.
8. The Application Load Balancer routes traffic to the active application task set.
9. The application connects to Amazon RDS PostgreSQL.

### Monitoring and Compliance Flow

- AWS Config evaluates configured resource compliance rules.
- EventBridge receives matching AWS Config compliance events.
- Amazon SNS is configured to deliver notifications.
- VPC Flow Logs capture network traffic information and deliver it to CloudWatch Logs.
- CloudWatch provides dashboards and alarms for selected application and infrastructure metrics.

## Technology Stack

| Category | Technologies |
|---|---|
| Cloud Platform | AWS |
| CI/CD | AWS CodePipeline, CodeBuild, CodeDeploy |
| Containers | Docker, Amazon ECS |
| Container Registry | Amazon ECR |
| Networking | Amazon VPC, Application Load Balancer, Security Groups |
| Database | Amazon RDS, PostgreSQL |
| Infrastructure Validation | Terraform, Checkov |
| Security Scanning | Trivy, Hadolint, npm audit |
| Monitoring | Amazon CloudWatch |
| Logging | VPC Flow Logs, CloudWatch Logs |
| Compliance | AWS Config |
| Event Notifications | Amazon EventBridge, Amazon SNS |
| Storage | Amazon S3 |

## Implementation Details

### 1. Containerization

- Created a Dockerfile to package the e-commerce application.
- Built container images for deployment.
- Used Amazon ECR as the container image registry.
- Integrated image publishing into the CI/CD workflow.

### 2. CI/CD Pipeline

Implemented an AWS CodePipeline workflow integrating:

- **CodePipeline:** Orchestrates the pipeline stages.
- **CodeBuild:** Executes build, validation, and image publishing tasks.
- **ECR:** Stores the application container image.
- **CodeDeploy:** Coordinates ECS Blue/Green deployments.

The pipeline includes validation and scanning steps such as:

- Terraform formatting, initialization, and validation.
- Checkov infrastructure-as-code scanning.
- Hadolint Dockerfile linting.
- npm audit dependency checks.
- Trivy container image scanning.

Trivy scanning was configured as informational rather than deployment-blocking. The checks therefore provide visibility into potential issues without claiming that every finding automatically prevents deployment.

### 3. Blue/Green Deployment

Implemented ECS Blue/Green deployment using AWS CodeDeploy and an Application Load Balancer.

The deployment setup uses separate Blue and Green target groups to support controlled traffic switching between application task sets.

**Verified result:** A deployment completed successfully, with the replacement task set receiving 100% of production traffic. The ECS service reported two running tasks, and the application's health endpoint confirmed database connectivity.

### 4. Database Integration

- Used Amazon RDS PostgreSQL as the application database.
- Configured the application to connect to the database.
- Verified database connectivity through the application health endpoint.
- Used a Single-AZ RDS deployment for this cost-conscious lab implementation.

### 5. Security and Compliance Monitoring

Configured AWS Config rules to evaluate selected AWS resource configurations, including:

- Restricted SSH access.
- Default security group restrictions.
- RDS storage encryption.
- S3 public-read access restrictions.

The restricted SSH rule was also used to demonstrate how a security configuration issue can be detected through AWS Config.

Not every Config rule was compliant at the time of the project evidence. The repository documents the observed compliance state rather than presenting the environment as fully compliant.

### 6. Logging and Monitoring

Implemented monitoring and logging components:

- Enabled VPC Flow Logs.
- Configured CloudWatch Logs for network traffic records.
- Created a CloudWatch dashboard for selected ALB, ECS, and RDS metrics.
- Configured CloudWatch alarms for selected infrastructure and application conditions.
- Created an SNS topic and email subscription for notifications.

Some alarms showed insufficient data during the lab period because their metrics did not have enough datapoints or the relevant conditions had not occurred.

### 7. Event-Driven Notifications

Configured an EventBridge rule to receive matching AWS Config non-compliance events and route notifications to an SNS topic.

The project includes evidence of the EventBridge configuration and SNS email notification setup. This should not be interpreted as proof that every possible compliance event was tested end-to-end.

### 8. Cross-Region Storage Replication

Configured an S3 cross-region replication exercise between the Mumbai and Singapore AWS regions.

A test object was used to verify replication. This was a storage replication exercise, not a complete application disaster-recovery or regional failover test.

## Deployment Results and Evidence

The repository includes screenshots and documentation showing the implementation and testing of the project.

Evidence includes:

- Successful CodePipeline execution.
- CodeBuild execution details.
- Amazon ECR repository.
- ECS cluster and service.
- Application Load Balancer and target groups.
- CodeDeploy deployment status.
- ECS task deployment status.
- RDS database configuration.
- Live application and health endpoint.
- AWS Config rules.
- VPC Flow Logs.
- CloudWatch alarms and dashboard.
- EventBridge rule configuration.
- SNS subscription and email notification evidence.

See the `Assignment-06/` and `Assignment-07/` directories for the supporting screenshots and project files.

## Repository Structure

```text
e-commerce-cicd-blue-green/
│
├── README.md
│
├── architecture/
│   ├── architecture-overview.pdf
│   └── architecture-notes.md
│
├── Assignment-06/
│   ├── Project-Files/
│   │   ├── Dockerfile
│   │   ├── buildspec.yml
│   │   ├── taskdef.json
│   │   └── appspec.yaml
│   │
│   └── Screenshots/
│
├── Assignment-07/
│   ├── Project-Files/
│   │
│   └── Screenshots/
│
└── docs/
    ├── ci-cd-workflow.md
    ├── security-and-monitoring.md
    └── cost-and-limitations.md
```

## Architecture and Implementation Notes

The included architecture PDF represents the broader reference architecture for the project. The actual lab implementation was adjusted to control AWS costs and stay within the available account resources.

Important implementation differences:

- The deployed RDS database used Single-AZ rather than Multi-AZ.
- AWS WAF appears in the reference architecture, but its deployment was not verified as part of the implemented environment.
- Some CloudWatch alarms had insufficient data during evidence collection.
- The S3 replication test did not constitute a full disaster-recovery exercise.
- AWS Config identified compliance findings that were documented rather than represented as fully resolved.

These distinctions are important when interpreting the architecture diagram and deployment evidence.

## Learning Outcomes

Through this project, I gained practical experience with:

- Designing and implementing AWS CI/CD workflows.
- Containerizing applications with Docker.
- Deploying applications on Amazon ECS.
- Implementing Blue/Green deployments with AWS CodeDeploy.
- Managing container images through Amazon ECR.
- Integrating PostgreSQL with a containerized application.
- Performing infrastructure and container security checks.
- Monitoring AWS resources with CloudWatch.
- Evaluating resource configurations with AWS Config.
- Working with VPC Flow Logs, EventBridge, and SNS.
- Documenting deployment evidence and infrastructure limitations.

## Project Information

**Program:** Zee Outsourcing Solutions DevOps Mentorship Program – Phase 2

**Cloud Provider:** Amazon Web Services

**Primary AWS Region:** Asia Pacific (Mumbai) – `ap-south-1`

**Secondary Region Used for Replication Exercise:** Asia Pacific (Singapore) – `ap-southeast-1`

**Application Source:** [SkyInfra/E-com-site](https://github.com/SkyInfra/E-com-site)

**Documentation and Project Repository:** [SkyInfra/devops-internship](https://github.com/SkyInfra/devops-internship)

---

*This project was implemented in a cost-conscious AWS lab environment. The documentation distinguishes verified deployment results from reference architecture components and features that were configured but not fully tested.*