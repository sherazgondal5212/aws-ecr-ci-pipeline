<div align="center">

# AWS ECR CI Pipeline

### Keyless GitHub Actions → Amazon ECR delivery using OIDC

![Navy](https://img.shields.io/badge/Gondal%20Digital%20Agency-Cloud%20%26%20DevOps-0B1F3A?style=for-the-badge&labelColor=0B1F3A&color=D4AF37)
![AWS ECR](https://img.shields.io/badge/AWS-ECR-0B1F3A?style=flat-square&logo=amazonaws&logoColor=D4AF37)
![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-0B1F3A?style=flat-square&logo=githubactions&logoColor=D4AF37)
![Docker](https://img.shields.io/badge/Docker-Containerized-0B1F3A?style=flat-square&logo=docker&logoColor=D4AF37)
![OIDC](https://img.shields.io/badge/Auth-OIDC%20%7C%20No%20Static%20Keys-0B1F3A?style=flat-square&logoColor=D4AF37)

**Push to `main` → image built → pushed to ECR in under 20 seconds, with zero stored AWS credentials.**

</div>

---

## 1. Hero Overview

| | |
|---|---|
| **Problem** | Manual `docker build` / `docker push` is slow, error-prone, and often relies on long-lived AWS keys stored in CI. |
| **Solution** | A GitHub Actions pipeline that authenticates to AWS with short-lived OIDC tokens and pushes versioned images to Amazon ECR automatically. |
| **Result** | Every push to `main` produces a traceable image tagged with the commit SHA and `latest`. No secrets in GitHub. |
| **Region** | `us-east-1` |

---

## 2. Architecture Diagram

```mermaid
flowchart LR
    A[Developer push to main] --> B[GitHub Actions workflow]
    B -->|1. request OIDC token| C[GitHub OIDC provider]
    B -->|2. AssumeRoleWithWebIdentity| D[AWS IAM role<br/>least privilege]
    D -->|3. temporary credentials| B
    B -->|4. docker build| E[Docker image]
    E -->|5. push: SHA + latest tags| F[(Amazon ECR<br/>gda-sample-app)]
```

**Security design**

- OIDC federation instead of IAM user access keys.
- Trust policy locked to one repository and one branch (`main`), audience `sts.amazonaws.com`.
- Role can push only to the single `gda-sample-app` repository (plus `ecr:GetAuthorizationToken`, required at account level by AWS).
- ECR scan-on-push enabled; lifecycle policy keeps the last 10 images.
- Container runs as a non-root user.

---

## 3. Terminal Screenshots

Real terminal output captured from AWS CloudShell. The 12-digit AWS account ID is masked.

**IAM role created**

```text
$ aws iam get-role --role-name gda-github-actions-ecr-role --query Role.Arn --output text
arn:aws:iam::XXXXXXXXXXXX:role/gda-github-actions-ecr-role
```

**OIDC provider registered**

```text
$ aws iam list-open-id-connect-providers
{
    "OpenIDConnectProviderList": [
        {
            "Arn": "arn:aws:iam::XXXXXXXXXXXX:oidc-provider/token.actions.githubusercontent.com"
        }
    ]
}
```

**ECR lifecycle policy**

```text
$ aws ecr get-lifecycle-policy --repository-name gda-sample-app --region us-east-1 --query lifecyclePolicyText --output text
{"rules":[{"rulePriority":1,"description":"Keep last 10 images","selection":{"tagStatus":"any","countType":"imageCountMoreThan","countNumber":10},"action":{"type":"expire"}}]}
```

**Image in ECR after the pipeline ran**

```text
$ aws ecr describe-images --repository-name gda-sample-app --region us-east-1 \
    --query 'imageDetails[].{tags:imageTags,pushed:imagePushedAt,sizeBytes:imageSizeInBytes}' --output table
+-----------------------------------+------------+----------------------------------------------------------+
|              pushed               | sizeBytes  |                          tags                            |
+-----------------------------------+------------+----------------------------------------------------------+
|  2026-12-05T05:30:34.517000+00:00 |  43265497  |  ['latest', 'a6177d87f929ca0a0546a2ef6a202fcddacbb68a']  |
+-----------------------------------+------------+----------------------------------------------------------+
```

The untagged entries in the raw output are the image index and attestation metadata produced by Docker BuildKit. They are normal.

---

## 4. Technical Workflow

1. **Trigger:** push to `main` (or manual `workflow_dispatch`).
2. **Checkout** the repository.
3. **Configure AWS credentials (OIDC):** the runner requests a GitHub OIDC token; AWS STS validates it against the role's trust policy and returns temporary credentials.
4. **Login to Amazon ECR** using the temporary credentials.
5. **Build** the Docker image and tag it with the commit SHA and `latest`.
6. **Push** both tags to ECR.

Workflow permissions are minimal: `id-token: write` (needed for OIDC) and `contents: read`.

---

## 5. Testing & Evidence

| Test | Result |
|---|---|
| Push to `main` triggers the pipeline automatically | Passed (runs #5 and #6 started from commits, not manually) |
| Manual trigger via `workflow_dispatch` | Passed (run #4) |
| Image appears in ECR with SHA and `latest` tags | Passed (see Section 3) |
| Trust policy restricts access to this repo and branch | Applied and verified with `aws iam get-role` |
| Clean workflow without debug step | Passed (runs #5 and #6) |

### Troubleshooting: a real issue solved

**Symptom:** the first runs failed at *Configure AWS credentials (OIDC)*:

```text
Error: Could not assume role with OIDC: Not authorized to perform sts:AssumeRoleWithWebIdentity
```

**Investigation:** verified the role ARN, OIDC provider client ID, and account ID (all correct). Added a temporary debug step to print the public claims of the GitHub OIDC token:

```text
SUB  = repo:sherazgondal5212@223060461/aws-ecr-ci-pipeline@1484319602:ref:refs/heads/main
REPO = sherazgondal5212/aws-ecr-ci-pipeline
REF  = refs/heads/main
AUD  = sts.amazonaws.com
```

**Root cause:** GitHub issued the `sub` claim with the immutable owner ID and repository ID embedded. The trust policy expected the classic `repo:<owner>/<repo>:ref:refs/heads/main` format, so the condition never matched.

**Fix:** updated the trust policy `sub` condition to the exact claim value, still restricted to one repo and one branch (no wildcards), removed the debug step, and re-ran. Pipeline passed.

**Lesson:** inspect the real token claims instead of guessing, and keep the trust policy narrow rather than widening it.

---

## 6. Automation Scripts Breakdown

| File / script | Purpose |
|---|---|
| `.github/workflows/ci.yml` | Pipeline definition: OIDC auth, ECR login, build, tag, push |
| `Dockerfile` | `python:3.12-slim` base, non-root `appuser`, exposes port 8080 |
| `app.py` | Minimal Python HTTP server used as the sample workload |
| `.dockerignore` | Keeps `.git`, `.github`, and `README.md` out of the build context |
| CloudShell: `aws ecr create-repository` + `put-lifecycle-policy` | Creates the repo with scan-on-push and keep-last-10 retention |
| CloudShell: `aws iam create-open-id-connect-provider` | Registers GitHub as a trusted identity provider |
| CloudShell: `aws iam create-role` + `put-role-policy` | Creates the role with a repo/branch-locked trust policy and ECR push-only permissions |

**Cleanup script** (to avoid charges when the project is no longer needed):

```bash
export AWS_REGION=us-east-1
aws ecr delete-repository --repository-name gda-sample-app --region $AWS_REGION --force
aws iam delete-role-policy --role-name gda-github-actions-ecr-role --policy-name ecr-push-only
aws iam delete-role --role-name gda-github-actions-ecr-role
# Only if no other project uses it:
# aws iam delete-open-id-connect-provider --open-id-connect-provider-arn arn:aws:iam::<ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com
```

---

## 7. Project Outcomes & Metrics

| Metric | Value |
|---|---|
| Stored AWS access keys | **0** |
| Pipeline duration (full run) | **16 to 17 seconds** |
| Image build and push step | **~7 seconds** |
| Image size | **~41 MB** |
| Tags per image | **2** (commit SHA + `latest`) |
| Successful pipeline runs | **3** (#4 manual, #5 and #6 push-triggered) |
| Image retention | Last **10** images (automatic cleanup) |
| Issue resolved | OIDC `sub` claim format mismatch |

---

## 8. GitHub & Live Links

| | |
|---|---|
| **Repository** | https://github.com/sherazgondal5212/aws-ecr-ci-pipeline |
| **Actions (pipeline runs)** | https://github.com/sherazgondal5212/aws-ecr-ci-pipeline/actions |
| **Live demo** | Not applicable. This is a CI pipeline project; the image is stored in a private ECR repository. |
| **Agency website** | https://gondaldigitalagency.com |
| **GitHub profile** | https://github.com/sherazgondal5212 |

**Next steps:** add a Trivy image scan stage, provision the ECR repo and IAM role with Terraform, and deploy the image to Amazon EKS.

---

## 9. Gondal Digital Agency

<div align="center">

**Gondal Digital Agency**
*Premium International Cloud & Digital Engineering Agency*

Cloud Architecture · DevOps · CI/CD · Infrastructure as Code · AWS Cost Optimization

Built by **Muhammad Sheraz Gondal**, Founder & CEO
[gondaldigitalagency.com](https://gondaldigitalagency.com)

</div>
