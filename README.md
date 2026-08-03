# greenops-scan

Cloud Carbon & Cost Scanner — identify waste, cut carbon, save money.

Scans your AWS infrastructure using read-only APIs and generates actionable reports with cost and carbon savings estimates.

Current package version: **0.1.13**.

## Quick Start

```bash
npx greenops-scan
```

## What It Scans

| Module | What it detects |
|--------|----------------|
| **EC2** | Idle instances, old-gen Intel → Graviton upgrades, unattached EBS volumes |
| **S3** | Missing lifecycle policies, version accumulation, large un-tiered buckets |
| **ECS** | Empty clusters, over-provisioned Fargate (validated via 30-day CloudWatch metrics) |
| **EKS** | Outdated K8s versions, non-Graviton node groups, no autoscaler |
| **Lambda** | Zombie functions, legacy runtimes, x86→ARM, over-provisioned memory |
| **RDS** | Idle databases, Graviton upgrades, Multi-AZ on non-prod, old snapshots |
| **ElastiCache** | Idle caches, Graviton upgrades |
| **CloudFront** | Unused distributions, missing HTTPS redirect, outdated TLS |
| **EBS Snapshots** | Old snapshots, unused AMIs |
| **Bedrock** | Idle provisioned throughput, unused custom models, stale agents, empty knowledge bases |

For the architecture of scanner modules and a step-by-step guide to adding a new module, see [`docs/scanner-modules.md`](./docs/scanner-modules.md).

## Features

- Interactive TUI with arrow-key profile and region selection
- IAM permission checking per module
- Parallel scanning with live progress display
- AWS Cost Explorer context and realism filters for savings estimates
- Carbon calculations using Green Software Foundation methodology
- JSON report export
- Branded PDF report generation
- Modular architecture — ready for GCP/Azure providers

## CLI Options

```
npx greenops-scan [options]

  -p, --provider <name>    Cloud provider: aws (skip interactive selection)
      --profile <name>     AWS profile name (skip interactive selection)
  -r, --region <code>      AWS region code, e.g. eu-west-1 (skip interactive selection)
  -s, --severity <levels>  Comma-separated severity filter: critical,high,medium,low
      --min-cost <amount>  Minimum monthly savings amount (USD) to include
      --endpoint-url <url> Custom AWS endpoint (e.g. http://localhost:4566 for LocalStack)
      --paid               Include actionable remediation steps in the PDF
  -h, --help               Show help
```

**Examples:**
```bash
# Fully non-interactive scan
npx greenops-scan --provider aws --profile production --region eu-west-1

# Show only high-impact findings
npx greenops-scan --severity high,critical

# Show findings with at least $100 in estimated monthly savings
npx greenops-scan --min-cost 100

# Combine options and include actionable remediation steps
npx greenops-scan --profile dev --region us-east-1 --severity medium,high,critical --paid
```

## Security

This scanner runs locally and uses **read-only** AWS APIs. Your cloud credentials never leave your machine.

## Requirements

- Node.js 18+
- AWS credentials configured in `~/.aws/credentials` or via environment variables (or dummy creds for LocalStack)
