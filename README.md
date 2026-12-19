# Project Bedrock

Online Boutique (microservices-demo v0.10.7) on Amazon EKS for InnovateMart, built with Terraform, ECR, an ALB, GitHub Actions (OIDC) and kube-prometheus-stack.

## Architecture

![Architecture](architecture.png)

The VPC (10.0.0.0/16) has 2 public and 2 private subnets across us-east-1a and us-east-1b, with one NAT gateway. The ALB sits in the public subnets. The EKS node group and ElastiCache sit in the private subnets. Images live in 11 ECR repositories, the Redis endpoint is stored in Secrets Manager, and GitHub Actions deploys through an OIDC role.

## Prerequisites

- AWS account, an IAM user (not root) with MFA, AWS CLI v2
- Terraform 1.11 or later, kubectl, Helm, Docker, Git, jq
- State bucket created by hand: bedrock-tfstate-bar0259 (versioning on, public access blocked)
- A public GitHub repository with an environment named production

## Rehearsal on the AWS Emulator

The Terraform has a use_emulator switch (default false). To rehearse for free:

1. Build and run the emulator in Docker on port 9297.
2. Point the shell at it with AWS_ENDPOINT_URL, AWS_CA_BUNDLE and the emulator credentials. The command aws sts get-caller-identity must show account 000000000000.
3. In terraform/, add emulator_override.tf (local backend, git-ignored), then run terraform apply -auto-approve -var-file=emulator.tfvars, followed by terraform plan -var-file=emulator.tfvars.

The outputs are saved in evidence/emulator-apply.txt and evidence/emulator-replan.txt.

## Deploy

1. In terraform/, run terraform init and terraform apply.
2. Push to main. The deploy workflow builds the 11 images for linux/amd64, tags them with the commit SHA, installs the AWS Load Balancer Controller, runs helm upgrade --install onlineboutique, applies k8s/ingress.yaml and checks /_healthz.
3. Install monitoring with helm upgrade --install kps oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack -n monitoring --create-namespace -f monitoring/kps-values.yaml

## Pipeline

- terraform.yml: on pull requests it runs fmt, validate and plan and posts the plan as a comment. On push to main it applies, in the production environment with a required reviewer.
- deploy.yml: builds 11 images in a matrix, then deploys with Helm and fails unless the store returns 200 on /_healthz.
- Both workflows authenticate with OIDC (role bedrock-github-actions). No AWS keys are stored.

## Teardown

Do these steps in order at the end of every work session:

1. kubectl delete -f k8s/ingress.yaml, then wait until the ALB is gone from the EC2 console.
2. helm uninstall kps -n monitoring, then helm uninstall onlineboutique -n online-boutique, then helm uninstall aws-load-balancer-controller -n kube-system.
3. terraform destroy.
4. Delete the access key of bedrock-dev-view if Terraform did not, then empty and delete the state bucket (only after the grade is published).
