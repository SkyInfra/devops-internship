# Cost choices and limitations

This project was implemented in a learning account with cost constraints. The deployed configuration therefore prioritised demonstrating the deployment workflow and core AWS integrations over enabling every high-availability feature in the reference architecture.

- RDS was configured Single-AZ rather than Multi-AZ.
- The architecture PDF includes design elements that may not have been deployed, including WAF and Multi-AZ database failover.
- S3 cross-region object replication was tested, but a complete regional application failover was not.
- The Trivy scan was informational (`--exit-code 0`) and did not block a build on findings.
- Some CloudWatch dashboard widgets had incomplete data.
- The environment was a lab deployment and should not be represented as a production-certified or fully disaster-recovery-tested system.

These constraints are documented to distinguish implemented functionality from reference design and future improvements.
