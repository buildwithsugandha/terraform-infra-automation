# Terraform Infrastructure Automation

> Modular, multi-environment AWS infrastructure using Terraform with remote state, workspaces, and GitHub Actions CI/CD.

## Architecture Overview

```
GitHub Repository
       │
       ├── Push to main ──────────────────────────────────┐
       │                                                   │
       ├── Pull Request                                    ▼
       │        │                              ┌─────────────────────┐
       │        ▼                              │   GitHub Actions    │
       │   terraform plan                      │   CI/CD Pipeline    │
       │   (PR comment)                        └──────────┬──────────┘
       │                                                  │
       │                              ┌───────────────────┼───────────────────┐
       │                              │                   │                   │
       │                    ┌─────────▼──────┐  ┌────────▼──────┐  ┌─────────▼──────┐
       │                    │   DEV Env      │  │  STAGING Env  │  │  PROD Env      │
       │                    │  terraform     │  │  terraform    │  │  terraform     │
       │                    │  workspace     │  │  workspace    │  │  workspace     │
       │                    └─────────┬──────┘  └────────┬──────┘  └─────────┬──────┘
       │                              │                   │                   │
       └──────────────────────────────▼───────────────────▼───────────────────▼
                                      │
                        ┌─────────────▼─────────────┐
                        │      AWS Infrastructure    │
                        │  VPC · EKS · RDS · IAM     │
                        └─────────────┬─────────────┘
                                      │
                        ┌─────────────▼─────────────┐
                        │    Remote State Backend    │
                        │  S3 Bucket + DynamoDB Lock │
                        └───────────────────────────┘
```

## Problem Statement

Manual infrastructure provisioning across dev/staging/prod environments leads to configuration drift, inconsistent deployments, and no audit trail for infrastructure changes.

## Solution

Modular Terraform codebase with environment separation:

- **Remote State**: S3 backend with DynamoDB locking prevents concurrent applies
- **Workspaces**: Isolated state per environment (dev/staging/prod)
- **Modules**: Reusable modules for VPC, EKS, RDS, and IAM — define once, use everywhere
- **CI/CD**: GitHub Actions runs `terraform plan` on PRs and `terraform apply` on merge to main

## Module Structure

```
terraform-infra-automation/
├── modules/
│   ├── vpc/          # VPC, subnets, route tables, IGW, NAT
│   ├── eks/          # EKS cluster, node groups, OIDC
│   ├── rds/          # RDS instance, subnet groups, parameter groups
│   └── iam/          # Roles, policies, instance profiles
├── environments/
│   ├── dev/
│   ├── staging/
│   └── prod/
├── .github/
│   └── workflows/
│       └── terraform.yml
└── README.md
```

## Key Outcomes

- Infrastructure changes reviewed via automated `terraform plan` output on every PR
- Environment parity enforced — dev mirrors prod configuration
- Remote state with locking prevents infrastructure corruption from concurrent runs
- Full audit trail of every infrastructure change via Git history

## Technologies

| Category | Tools |
|---|---|
| IaC | Terraform |
| Cloud | AWS (VPC, EKS, RDS, IAM, S3, DynamoDB) |
| CI/CD | GitHub Actions |
| State | S3 + DynamoDB |

## Author

**Sugandha Vashishtha** — Cloud & Site Reliability Engineer  
[LinkedIn](https://linkedin.com/in/sugandha-vashishtha) · [Portfolio](https://sugandha.dev)
