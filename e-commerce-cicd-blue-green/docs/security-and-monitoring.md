# Security, logging, and monitoring

## Security and configuration checks

- Checkov scans the Terraform configuration.
- Hadolint checks Dockerfile practices.
- `npm audit` checks Node.js dependency advisories at the configured severity threshold.
- Trivy scans the built container image.
- AWS Config evaluates selected configuration rules, including restricted SSH access, default security group closure, RDS storage encryption, and S3 public-read controls.

The final review recorded non-compliant findings for selected AWS Config rules. The evidence should be read as a record of the evaluation state, not as a blanket compliance certification.

## Logging and alerting

- VPC Flow Logs capture network traffic metadata.
- ECS application logs are sent to CloudWatch Logs.
- CloudWatch alarms cover selected ALB, ECS, and RDS metrics.
- EventBridge is configured to match AWS Config non-compliance change events and route them to SNS.

The dashboard contained some widgets with no data or incomplete metric coverage. An end-to-end EventBridge alert test was not confirmed in the evidence reviewed.
