# Architecture and deployment notes

## Reference architecture versus lab deployment

The included architecture PDF presents the broader target design, including multi-AZ network placement and a Multi-AZ database illustration. The actual lab deployment was adapted to the available AWS Free Tier and cost constraints.

- The RDS instance was deployed as **Single-AZ**, not Multi-AZ.
- The architecture diagram should be read as an overall design view, not as proof that every pictured service was deployed.
- AWS WAF is shown in the reference diagram; deployment evidence for WAF was not included in the assignment evidence reviewed.
- S3 replication was tested for an object in the secondary region. This does not establish a complete application or database failover capability.

## Main traffic path

Client traffic enters through the Application Load Balancer and is routed to the ECS application tasks through the active target group. CodeDeploy manages the Blue/Green task-set transition.

## Regions

The primary deployment was in `ap-south-1` (Mumbai). Singapore (`ap-southeast-1`) was used for the S3 replication exercise.
