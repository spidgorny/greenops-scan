# Find AWS cost waste in one command

Free, read-only CLI & MCP server that scans your AWS account for idle and over-provisioned resources, then shows how much money and carbon you can save.

```bash
npx greenops-scan
```

![Demo](assets/screenshot.png)

## How it works

1. Run `npx greenops-scan` in any terminal (no install, no signup, no credit card).
2. Pick your AWS profile and region.
3. The scanner calls 49 strictly metadata-only AWS read APIs to check EC2, S3, ECS/Fargate, EKS, Lambda, RDS, ElastiCache, CloudFront, EBS snapshots/AMIs, OpenSearch, ECR, CloudWatch, Bedrock, and VPC endpoints.
4. Get a colorized terminal summary, a JSON file (`greenops-*.json`), and a PDF report ranked by estimated monthly dollar savings and modeled CO₂ reduction, plus suggested `aws` CLI commands to review.

For automation or CI:

```bash
npx greenops-scan --non-interactive --json --profile prod --region eu-west-1
```

For AI coding assistants (Claude, Cursor, ChatGPT) via MCP — see [`SKILL.md`](./SKILL.md):

```json
{
  "mcpServers": {
    "greenops": {
      "command": "npx",
      "args": ["-y", "greenops-scan", "mcp"]
    }
  }
}
```

## Explore your report in the browser (zero IAM)

Drop your generated `greenops-*.json` into the interactive [GreenOps Report Explorer](https://greenops.cloud/explore) to filter by service or severity, jump straight to resources in the AWS Console, and copy Jira/Markdown tickets — processed **100% locally in your browser** unless you choose to save it to a workspace.

Want to see what it looks like before running a scan? [Load the sanitized $2,209/mo sample scan](https://greenops.cloud/explore?demo=1).

## Common findings

- **Over-provisioned Fargate services** — sized for peak traffic (validated against 30 days of CloudWatch metrics)
- **Idle EC2 instances & RDS databases** — low utilization, non-prod Multi-AZ, and paid AWS Extended Support traps
- **Hidden networking taxes** — NAT Gateways paying $0.045/GB to reach S3/DynamoDB instead of a free VPC Gateway Endpoint
- **Orphaned EBS volumes & old snapshots** — paying for storage no one uses
- **x86 Lambda functions & legacy runtimes** — Graviton/ARM upgrades and memory right-sizing
- **Untiered S3 data** — missing lifecycle policies and accumulating object versions
- **Empty ECS/EKS clusters** — outdated Kubernetes versions and missing autoscaling
- **Idle Bedrock provisioned throughput** — unused custom models and stale agents

## Security & auditability

- **49 metadata-only AWS read APIs:** Strictly `Describe`/`List`/`GetMetric*` and Cost Explorer calls — **zero** `s3:GetObject`, **zero** Secrets Manager or SSM Parameter Store reads, and **zero** write/delete operations.
- **Runs 100% locally:** Your AWS credentials never leave your machine. No outbound network requests are made to `greenops.cloud` unless you explicitly opt in to `--share` or the optional end-of-scan email prompt.
- **Unminified, auditable npm package:** GreenOps Scan is free to use under a proprietary license (see [`LICENSE`](./LICENSE); source repository is not public), and the published JavaScript in `node_modules/greenops-scan/dist` ships **unminified** so your security team can inspect every AWS SDK call before running it.

## Need ongoing monitoring across accounts?

[GreenOps Cloud](https://greenops.cloud) adds scheduled scans (using the same 49-action least-privilege inline IAM policy), zero-IAM CLI JSON imports, multi-account dashboards, and team workflows.

Found a bug, false positive, or missing AWS check? Open an issue in this repository.
