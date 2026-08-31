# Find AWS cost waste in one command

Free CLI that scans your AWS account for idle and over-provisioned resources, then shows how much money and carbon you can save.

```bash
npx greenops-scan
```

![Demo](assets/screenshot.png)

## How it works

1. Run `npx greenops-scan` in any terminal.
2. Pick your AWS profile and region.
3. The scanner uses read-only AWS APIs to check EC2, S3, ECS/Fargate, EKS, Lambda, RDS, ElastiCache, CloudFront, EBS snapshots/AMIs, Bedrock, and VPC endpoints.
4. Get a colorized report with estimated monthly savings in dollars and CO₂, plus suggested `aws` CLI commands to review.

For automation or CI:

```bash
npx greenops-scan --non-interactive --json --profile prod --region eu-west-1
```

## Common findings

- **Idle EC2 instances** — running at low CPU for 30 days
- **Orphaned EBS volumes and old snapshots** — paying for storage no one uses
- **Over-provisioned Fargate services** — sized for peak traffic that never happens
- **x86 Lambda functions** that could run on Graviton/ARM
- **Old RDS databases** and non-production Multi-AZ deployments
- **Untiered S3 data** and accumulating object versions
- **Empty ECS/EKS clusters** and missing autoscaling
- **Idle Bedrock provisioned throughput** and stale agents

## Security

`greenops-scan` runs locally and uses read-only AWS APIs. Your credentials never leave your machine.

## Need team-wide reporting?

GreenOps Cloud adds recurring scans, shared dashboards, and remediation workflows: https://greenops.cloud
