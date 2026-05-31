# 🔄 GitHub Actions CI/CD Templates

[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/features/actions)
[![DevSecOps](https://img.shields.io/badge/DevSecOps-Shift--Left-red?style=flat-square)](https://owasp.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

Reusable GitHub Actions CI/CD pipeline templates with policy-as-code gates, SAST scanning, secrets detection, and multi-environment deployments to AWS EKS.

## 📁 Templates

| Template | Description |
|---|---|
| `python-ci.yml` | Python app — lint, test, SAST, Docker build & push |
| `node-ci.yml` | Node.js — lint, test, audit, Docker build & push |
| `terraform-cd.yml` | Terraform plan/apply with OPA policy gates |
| `eks-deploy.yml` | Multi-environment EKS deployment with blue/green |
| `devsecops-scan.yml` | Full security scan — Trivy, Snyk, Semgrep, Gitleaks |

## 🚀 Usage

Copy any workflow file into your repo at `.github/workflows/` and configure the required secrets:

```yaml
# Required GitHub Secrets:
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_REGION
ECR_REPOSITORY
EKS_CLUSTER_NAME
SONAR_TOKEN
SNYK_TOKEN
```

## 🔐 Security Gates

Every pipeline enforces shift-left DevSecOps:
- **SAST** — SonarQube static code analysis
- **Container scanning** — Trivy vulnerability scan on Docker images
- **Secrets detection** — Gitleaks prevents credential leaks
- **Dependency audit** — Snyk SCA for known CVEs
- **Policy-as-code** — OPA gates block non-compliant Terraform plans

## 🧑‍💻 Author

**Sai Babji Kommera** — Senior DevOps / SRE Engineer
[LinkedIn](https://www.linkedin.com/in/sai-babji-kommera-a3b953396/) · saibabji1@gmail.com
