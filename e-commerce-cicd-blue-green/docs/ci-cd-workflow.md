# CI/CD workflow

1. A source change is committed to the GitHub application repository.
2. AWS CodePipeline starts the configured pipeline.
3. CodeBuild installs the required tools and runs configured validation and security checks.
4. The application container image is built and pushed to Amazon ECR.
5. The deployment artifact supplies the image reference and ECS deployment specifications.
6. AWS CodeDeploy performs the ECS Blue/Green deployment and shifts traffic through the load balancer target groups.
7. Deployment and application health are checked using the available ECS, CodeDeploy, ALB, and application evidence.

## Build checks

The recorded buildspec runs Terraform `fmt`, `init -backend=false`, and `validate`; Checkov; Hadolint; `npm ci`; Node.js syntax validation; `npm audit --audit-level=high`; and a Trivy scan for HIGH and CRITICAL findings.

**Important:** Trivy is invoked with `--exit-code 0`. This makes the scan informational rather than a blocking security gate.
