# Terraform AWS EKS Cluster

Production-oriented Terraform configuration for an Amazon EKS cluster.

## Features

- VPC with public & private subnets
- EKS cluster (latest stable version)
- Managed node groups
- IRSA (IAM Roles for Service Accounts) ready
- Cluster autoscaler IAM policy example
- Essential tags and security groups

## Prerequisites

- Terraform >= 1.5
- AWS CLI configured
- kubectl

## Usage

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

After apply:

```bash
aws eks update-kubeconfig --name <cluster-name> --region <region>
kubectl get nodes
```

## Structure

```
├── main.tf
├── variables.tf
├── outputs.tf
├── vpc.tf
└── eks.tf
```

> Note: This is a clean starter. For production, add remote state, stricter security groups, and private API endpoint.
