:: {align="center"}
# AWS ECR CI Pipeline

### Secure, keyless Docker image delivery from GitHub Actions to Amazon Elastic Container Registry

[![Build and Push to
ECR](https://github.com/sherazgondal5212/aws-ecr-ci-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/sherazgondal5212/aws-ecr-ci-pipeline/actions/workflows/ci.yml)
[![AWS](https://img.shields.io/badge/Cloud-AWS-orange?logo=amazonaws)](https://aws.amazon.com/)
[![Docker](https://img.shields.io/badge/Container-Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![GitHub
Actions](https://img.shields.io/badge/CI-GitHub_Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)

**Push code to `main` → build a Docker image → authenticate to AWS with
OIDC → publish the image to Amazon ECR.**

[Repository](https://github.com/sherazgondal5212/aws-ecr-ci-pipeline) ·
[Workflow
runs](https://github.com/sherazgondal5212/aws-ecr-ci-pipeline/actions) ·
[GitHub profile](https://github.com/sherazgondal5212)
:::1. Project Overview
This project demonstrates an automated container image delivery pipeline
using GitHub Actions, Docker, AWS IAM OpenID Connect (OIDC), and Amazon
Elastic Container Registry (ECR).

When code is pushed to the main branch, GitHub Actions builds the
application image and publishes it to a private ECR repository. AWS
authentication uses short-lived credentials obtained through OIDC
federation rather than long-lived AWS access keys stored in GitHub.

  Item                 Implementation
  Project              AWS ECR CI Pipeline
Cloud provider       Amazon Web Services
AWS Region           us-east-1
Container registry   Amazon ECR
ECR repository       gda-sample-app
CI platform          GitHub Actions
Authentication       GitHub OIDC + AWS IAM role
Image tags           Git commit SHA and latest
Application          Minimal Python HTTP server
Container port       8080
2. Business Problem & Solution
Problem
A manual image publishing process requires developers to build and push
images themselves. CI systems that use long-lived AWS access keys also
increase credential-management and exposure risks.
Solution
This pipeline automates image publishing and uses GitHub OIDC federation
to request temporary AWS credentials. The IAM role is restricted to the
intended GitHub repository and main branch, and its permissions are
scoped to the ECR publishing task.
Outcome
- Image builds and publishing run automatically on pushes to main.
- A manual workflow_dispatch trigger is also available.
- Each image is tagged with its source commit SHA and latest.
- No long-lived AWS access key is required in GitHub repository
  secrets.
- The published image is stored in a private Amazon ECR repository.
3. Architecture
```mermaid
flowchart LR
    A[Developer pushes code to main] --> B[GitHub Actions]
    B --> C[GitHub OIDC token]
    C --> D[AWS IAM role trust policy]
    D --> E[AWS STS temporary credentials]
    E --> B
    B --> F[Build Docker image]
    F --> G[Tag with commit SHA and latest]
    G --> H[Push image]
    H --> I[(Private Amazon ECR)]
```
Security controls
- OIDC federation is used instead of static AWS access keys.
- The IAM trust policy is restricted to this repository and the main
  branch.
- The role grants ECR publishing permissions for the intended
  repository, plus ecr:GetAuthorizationToken for registry
  authentication.
- ECR scan-on-push is enabled.
- An ECR lifecycle policy is configured to retain the most recent 10
  images.
- The application container runs as a non-root user.
The trust policy and IAM permissions must be reviewed in the AWS
account before reusing this configuration in another environment.

4. Technology Stack
  Technology                 Purpose
  AWS IAM                    Role, trust relationship and permissions
AWS STS                    Temporary credentials through OIDC
Amazon ECR                 Private Docker image registry
GitHub Actions             CI workflow automation
GitHub OIDC                Keyless identity federation
Docker                     Application container build
Python 3.12                Sample application runtime
AWS CloudShell / AWS CLI   AWS resource setup and verification
5. CI Workflow
The workflow is defined in .github/workflows/ci.yml.
1. Trigger: a push to main or a manual workflow_dispatch event
   starts the workflow.
2. Checkout: GitHub Actions checks out the repository source.
3. OIDC authentication: the runner requests a GitHub OIDC token and
   assumes the configured AWS IAM role.
4. ECR login: the workflow authenticates Docker to Amazon ECR.
5. Build: Docker builds the image using the repository's
   Dockerfile.
6. Tag: the image receives the full Git commit SHA and latest
   tags.
7. Push: both tags are pushed to the configured ECR repository.
Image naming
<account-id>.dkr.ecr.<region>.amazonaws.com/gda-sample-app:<commit-sha>
<account-id>.dkr.ecr.<region>.amazonaws.com/gda-sample-app:latest
The commit-SHA tag identifies the source revision and is preferable to
latest when selecting a specific image for deployment.
6. Repository Structure
aws-ecr-ci-pipeline/
├── .github/
│   └── workflows/
│       └── ci.yml
├── .dockerignore
├── Dockerfile
├── app.py
└── README.md
  File                                Responsibility
  .github/workflows/ci.yml          OIDC authentication, ECR login,
Docker build, tagging and push

  Dockerfile                        Defines the Python application
image and non-root runtime user

  app.py                            Minimal Python HTTP server used as
the sample workload

  .dockerignore                     Excludes unnecessary files from the
Docker build context
README.md                         Project documentation and
verification record
7. AWS Configuration Prerequisites
Before running the workflow, prepare the following in the AWS account:
- An ECR repository named gda-sample-app in us-east-1.
- The GitHub OIDC identity provider:
  token.actions.githubusercontent.com, with audience
  sts.amazonaws.com.
- An IAM role with a trust policy matching this repository and the
  main branch.
- An IAM permissions policy that allows authentication to ECR and
  image push operations only for the intended repository.
- ECR scan-on-push and the image lifecycle policy, if those controls
  are required for your environment.
Configure the workflow role
The current workflow contains a role-to-assume value. When adapting
the project, replace it with the ARN of the IAM role created in your AWS
account:
- name: Configure AWS credentials (OIDC)
  uses: aws-actions/configure-aws-credentials@v4
  with:
    role-to-assume: arn:aws:iam::<AWS_ACCOUNT_ID>:role/<IAM_ROLE_NAME>
    aws-region: ${{ env.AWS_REGION }}
The example above is a configuration template. Do not commit AWS access
keys or other credentials to the repository.
Workflow permissions
The workflow uses these GitHub Actions permissions:
permissions:
  id-token: write
  contents: read
id-token: write allows the job to request an OIDC token.
contents: read allows the job to check out the repository.
8. Verification & Evidence
The following results were recorded during the project verification on
December 5, 2026.

  Verification                           Recorded result
  Push to main triggers workflow       Passed
Manual workflow trigger                Passed
AWS OIDC role assumption               Passed after trust-policy correction
Docker image build                     Passed
Push to Amazon ECR                     Passed
Commit SHA tag                         Verified
latest tag                           Verified
ECR image scan-on-push configuration   Configured
ECR lifecycle policy                   Configured to retain the latest 10 images
Recorded ECR image evidence
- AWS Region: us-east-1
- ECR repository: gda-sample-app
- Image size: approximately 43.3 MB (43,265,497 bytes)
- Tags observed: latest and commit
  a6177d87f929ca0a0546a2ef6a202fcddacbb68a
GitHub Actions runs
The repository's Actions page showed four successful workflow runs on
December 5, 2026:

  Run   Trigger              Duration Result
  #4    Manual             17 seconds Passed
#5    Push to main     17 seconds Passed
#6    Push to main     16 seconds Passed
#7    Push to main     15 seconds Passed

View the workflow
runs

Durations and run counts are point-in-time evidence and may change as
new workflow runs are added.
9. Troubleshooting: OIDC Trust Policy
During initial testing, the workflow failed at the AWS credentials
configuration step with an sts:AssumeRoleWithWebIdentity authorization
error.
Investigation
The IAM role ARN, OIDC provider audience, and AWS account configuration
were checked. The GitHub OIDC token's subject (sub) claim was then
inspected.

The token subject included immutable owner and repository identifiers,
while the original IAM trust policy expected the classic
repo:<owner>/<repo>:ref:refs/heads/main format.
Resolution
The trust policy was updated to match the actual subject claim while
remaining restricted to the intended repository and main branch. The
temporary diagnostic step was removed, and subsequent workflow runs
succeeded.

Lesson: inspect the actual OIDC claims and use a narrowly scoped
trust policy. Do not solve an identity mismatch by broadly allowing
repositories or branches.
10. Security Considerations & Next Improvements
The current implementation demonstrates OIDC-based authentication and
scoped ECR publishing. It is a CI image-delivery pipeline; it does
not currently deploy the application to ECS, EKS, or EC2.

Recommended next improvements:
- Pin third-party GitHub Actions to verified commit SHAs.
- Add an image vulnerability scan, for example with Trivy, and define
  a failure threshold.
- Add automated application tests before image publishing.
- Capture and expose the image digest as a workflow output.
- Move account-specific configuration into controlled GitHub variables
  or environment configuration.
- Add workflow concurrency controls.
- Provision ECR and IAM resources through Terraform.
- Add a separate, approval-controlled deployment workflow for ECS or
  EKS.
- Add deployment health checks and a rollback procedure when a
  deployment stage is implemented.
These are roadmap items and should not be considered implemented until
they are built and verified.
11. Cleanup & Cost Awareness
The ECR repository stores container images and may incur storage
charges. Delete project resources only after confirming that they are
not used by another workload.

Example cleanup commands:
export AWS_REGION=us-east-1
export ECR_REPOSITORY=gda-sample-app
export IAM_ROLE_NAME=gda-github-actions-ecr-role

# Delete the ECR repository and its images
aws ecr delete-repository \
  --repository-name "$ECR_REPOSITORY" \
  --region "$AWS_REGION" \
  --force

# Remove the inline policy and IAM role
aws iam delete-role-policy \
  --role-name "$IAM_ROLE_NAME" \
  --policy-name ecr-push-only

aws iam delete-role \
  --role-name "$IAM_ROLE_NAME"
The GitHub OIDC provider may be shared by other repositories or
projects. Delete it only after confirming that no other IAM role depends
on it.
# Only if this OIDC provider is dedicated to this project
# and no other role or repository uses it:
aws iam delete-open-id-connect-provider \
  --open-id-connect-provider-arn \
  arn:aws:iam::<AWS_ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com
These commands delete AWS resources. Verify the AWS account, region,
resource names, and dependencies before running them.
12. Project Links
  Resource                            Link
  Source repository                   aws-ecr-ci-pipeline

  GitHub Actions                      Pipeline runs

  GitHub profile                      sherazgondal5212
Agency website                      Gondal Digital Agency
Live application demo: Not currently available. This project
publishes a container image to a private Amazon ECR repository; no
public application deployment is included.
13. About the Project
Gondal Digital Agency --- Cloud & DevOps Engineering

Cloud Architecture · AWS · DevOps Automation · CI/CD · Infrastructure as
Code

This project was developed as a hands-on Cloud/DevOps portfolio
implementation to demonstrate secure AWS authentication, container image
automation, and repeatable CI workflows.

Author: Muhammad Sheraz Gondal
GitHub: @sherazgondal5212
Agency: gondaldigitalagency.com
::: {align="center"}
**Build securely. Automate consistently. Deliver confidently.**
:::
