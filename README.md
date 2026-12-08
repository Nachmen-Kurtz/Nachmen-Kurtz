# Nachmen Kurtz

**DevOps & Cloud Infrastructure Engineer** · Bat Yam, Israel

![AWS](https://img.shields.io/badge/AWS-232F3E?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0iI2ZmZiIgZD0iTTYuNSAxOWE0LjUgNC41IDAgMCAxLS40Mi04Ljk4QTYgNiAwIDAgMSAxNy42NSA4LjYgNSA1IDAgMCAxIDE3LjUgMTl6Ii8+PC9zdmc+Cg==)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)
![OpenTofu](https://img.shields.io/badge/OpenTofu-FFDA18?logo=opentofu&logoColor=black)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?logo=gitlab&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIiIGQ9Ik01IDEyaDE0Ii8+PGNpcmNsZSBjeD0iNCIgY3k9IjEyIiByPSIzIiBmaWxsPSIjZmZmIi8+PGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMyIgZmlsbD0iI2ZmZiIvPjxjaXJjbGUgY3g9IjIwIiBjeT0iMTIiIHI9IjMiIGZpbGw9IiNmZmYiLz48L3N2Zz4K)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)

[![Blog](https://img.shields.io/badge/Blog-nachmenk.com-0A66C2?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIiPjxjaXJjbGUgY3g9IjEyIiBjeT0iMTIiIHI9IjkiLz48cGF0aCBkPSJNMyAxMmgxOE0xMiAzYzIuNSAyLjUgMy44IDUuNSAzLjggOXMtMS4zIDYuNS0zLjggOWMtMi41LTIuNS0zLjgtNS41LTMuOC05UzkuNSA1LjUgMTIgM3oiLz48L3N2Zz4K)](https://nachmenk.com)
[![GitHub](https://img.shields.io/badge/GitHub-Nachmen--Kurtz-181717?logo=github&logoColor=white)](https://github.com/Nachmen-Kurtz)
[![GitLab](https://img.shields.io/badge/GitLab-nachmen-FC6D26?logo=gitlab&logoColor=white)](https://gitlab.com/nachmen)

DevOps engineer at Malam Team, responsible for the AWS infrastructure of Focus (פוקוס) and
Richvit (רכבית) across 7 AWS accounts. I define infrastructure as code with Terraform and
OpenTofu and build pipelines in GitLab CI and Azure DevOps, with a focus on least privilege,
security and cost reduction.

AWS Certified Developer - Associate · AWS Certified Cloud Practitioner

---

## What I work on

- **Infrastructure as code**: full Terraform definitions for Preprod and Production
  environments: VPC, ALB, ECS with Auto Scaling, API Gateway, Lambda, ElastiCache, EFS, WAF,
  KMS and Secrets Manager.
- **CI/CD without static keys**: Azure DevOps → AWS through OIDC, with an IAM role limited to
  a single branch; container pipeline Docker → ECR → Secrets Manager → ECS.
- **Cost automation**: an OpenTofu module with EventBridge Scheduler that stops and starts EC2
  on the work week, cutting running hours by 64% (168 → 60 hours a week), plus nightly RDS
  shutdown.
- **Network access at scale**: dynamic SFTP allowlist for 171 customers in OpenTofu, with
  automatic splitting across Security Groups to stay within AWS rule limits, and duplicate
  detection.
- **State bootstrap tooling**: a Python (boto3) script that creates secure Terraform/OpenTofu
  state storage: encrypted, versioned S3 bucket with public access blocked, and a DynamoDB lock
  table.
- **AI agents in the workflow**: directing Claude Code agents to map deployed AWS resources
  and write Terraform code, with read-only access and manual approval of every change.

## Tech stack

| Area                    | Tools                                                                 |
|-------------------------|-----------------------------------------------------------------------|
| Cloud (AWS)             | EC2, VPC, S3, RDS, Lambda, IAM, ECS (Fargate), ECR, API Gateway, CloudFront, ElastiCache, EFS, WAF, KMS, Secrets Manager, EventBridge Scheduler, DynamoDB, CloudWatch, CloudTrail, AWS Backup, WorkSpaces |
| Infrastructure as code  | Terraform, OpenTofu, CloudFormation                                   |
| CI/CD                   | GitLab CI, Azure DevOps Pipelines, Git                                |
| Containers              | Docker, Podman, ECS, ECR, Kubernetes (home lab, kind)                 |
| Scripting               | Python (boto3), Bash                                                  |
| OS & tools              | Linux (advanced CLI), AWS CLI                                         |
| AI                      | Claude Code (agent-directed IaC and AWS resource mapping)             |

## Writing

I write Hebrew-language guides on Linux, CLI tools and AWS:

- Blog: [nachmenk.com](https://nachmenk.com)
- Linux fundamentals guides with original diagrams: [github.com/Nachmen-Kurtz](https://github.com/Nachmen-Kurtz)

## Contact

- Email: [nachmenkurtz@gmail.com](mailto:nachmenkurtz@gmail.com)
- GitHub: [Nachmen-Kurtz](https://github.com/Nachmen-Kurtz)
- GitLab: [nachmen](https://gitlab.com/nachmen)
