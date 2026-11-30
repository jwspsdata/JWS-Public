# AWS Deployment

Reference for the AWS deployment of TechGuides — written against what was actually built, not a proposal. This is a self-funded, cost-conscious **demonstration** of deploying a Dockerized version[...]

## Part 1 — What was actually deployed

### Architecture

A single EC2 instance runs a container built from a multi-stage Dockerfile, pulled from a private ECR repository. The image bakes the app's retrieval index and source documents directly into the bu[...]

## Part 1 — What was actually deployed

### Architecture

A single EC2 instance runs a container built from a multi-stage Dockerfile, pulled from a private ECR repository. The image bakes the app's retrieval index and source documents directly into the bu[...]

| Component | Choice | Why |
|---|---|---|
| Compute | EC2, single instance, `t3.medium` | Cheapest to control for a stop-when-not-demoing usage pattern — $0 compute while stopped |
| OS | Amazon Linux 2023 | Matches the Dockerfile's Linux base directly; ~half the hourly cost of the Windows Server equivalent |
| Registry | Amazon ECR | AWS-native auth (IAM, not a separate login), automatic vulnerability scanning on push |
| Secret storage | SSM Parameter Store (SecureString) | The Anthropic API key never appears in EC2 user-data or a config file |
| Instance access | SSM Session Manager | No open SSH port, no key pair to manage — access is IAM-gated, not network-gated |
| Public IP | Ephemeral (no Elastic IP) | AWS bills hourly for all public IPv4s now, attached or not — the free ephemeral IP is cheaper for an instance that's mostly stopped |
| Cost safety net | AWS Budget, $10/month, 50%/100% email alerts | Catches an accidentally-left-running instance |

### What was created

- ECR repository `techguides` (private AWS account, `us-east-1`), scan-on-push enabled, lifecycle policy capping stored images at the 3 most recent.
- IAM role `techguides-ec2-role` / instance profile `techguides-ec2-profile`: ECR read access, SSM managed instance access, and an inline policy scoping `ssm:GetParameter` to exactly one parameter[...]
- SSM parameter `/techguides/anthropic-api-key` (SecureString).
- Security group `techguides-demo-sg`: inbound 8501/tcp restricted to a single IP (the deployer's own, at creation time) — no port 22.
- EC2 instance (Amazon Linux 2023, `t3.medium`, 20GB gp3), launched with a user-data boot script that installs Docker, authenticates to ECR, pulls the image, fetches the API key from SSM, and runs[...]
- AWS Budget `techguides-demo-budget`.

### Build and push

```bash
docker build -t techguides:local .

# Auth (see "PowerShell + ECR" note below if this fails with a 400 on Windows)
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.us-east-1.amazonaws.com

docker tag techguides:local <account-id>.dkr.ecr.us-east-1.amazonaws.com/techguides:0.1.0
docker tag techguides:local <account-id>.dkr.ecr.us-east-1.amazonaws.com/techguides:latest

docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/techguides:0.1.0
docker push <account-id>.dkr.ecr.us-east-1.amazonaws.com/techguides:latest
```

## Related

- Live demo: [jws-ai-portfolio.streamlit.app](https://jws-ai-portfolio.streamlit.app/), under "TechGuides"
