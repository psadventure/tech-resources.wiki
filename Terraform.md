# Terraform Learning Guide

## Overview

**Terraform** is an open-source **Infrastructure as Code (IaC)** tool developed by HashiCorp.  
It allows you to define, provision, and manage cloud infrastructure using declarative configuration files.

🔗 **Official Documentation:** [Terraform Introduction](https://developer.hashicorp.com/terraform/intro)

---
[Install Terraform ](https://developer.hashicorp.com/terraform/install)
*     brew tap hashicorp/tap
*     brew install hashicorp/tap/terraform
*     terraform -version 

## 🧭 Project Setup

```bash
 AI-workshop % cd terraform/learning 
learning % ls -a 
.  ..  main.tf

### contents of main.tf 

terraform {
  required_version = ">= 1.5.0" # optional but recommended
  backend "s3" {}
}

provider "aws" {
  region = "us-east-1"
}

# --- SNS Topic ---
resource "aws_sns_topic" "fatcontroller" {
  name = "FATcontroller"
}

# --- DynamoDB Table ---
resource "aws_dynamodb_table" "ddbtable" {
  name           = "DDBtable"
  billing_mode   = "PROVISIONED"
  read_capacity  = 2
  write_capacity = 2
  hash_key       = "ID"

  attribute {
    name = "ID"
    type = "S"
  }
}

# --- Outputs ---
output "RideUpdatesSNStopic" {
  description = "SNS topic to receive ride uptime updates"
  value       = aws_sns_topic.fatcontroller.arn
}

output "aws_dynamodb_table" {
  description = "DynamoDB table ARN"
  value       = aws_dynamodb_table.ddbtable.arn
}

# initializing Terraform

Run the initialization:

terraform init

# command error 
Error: Missing region value
│ on main.tf line 3, in terraform:
│ 3:   backend "s3" {}
│ 
│ The "region" attribute or the "AWS_REGION" or "AWS_DEFAULT_REGION" environment variables must be set.

# fix Set your AWS region before initializing:

export AWS_DEFAULT_REGION=us-east-1
terraform init

### Initialization Output:

Configures backend s3

Downloads provider plugins

Creates .terraform.lock.hcl


🧩 Planning the Infrastructure

terraform plan

Terraform Plan Summary

Add: 2 resources

Change: 0

Destroy: 0

Planned Resources:

aws_dynamodb_table.ddbtable

aws_sns_topic.fatcontroller

Outputs:

RideUpdatesSNStopic

aws_dynamodb_table

💡 Use terraform plan -out=tfplan to save the plan for a reproducible apply.

🚀 Applying the Configuration

terraform apply

After typing yes, you’ll see:

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

Outputs:
RideUpdatesSNStopic = "arn:aws:sns:us-east-1:194526776151:FATcontroller"
aws_dynamodb_table  = "arn:aws:dynamodb:us-east-1:194526776151:table/DDBtable"

🧹 Destroying the Infrastructure
To remove all created resources:
terraform destroy

Confirm when prompted:

Do you really want to destroy all resources?
Only 'yes' will be accepted to confirm.

Example result:

Destroy complete! Resources: 2 destroyed.

## ✅ Summary of Commands
terraform init | Initialize Terraform and download providers
terraform plan | Preview infrastructure changes
terraform apply | Create or modify infrastructure
terraform destroy | Remove managed resources
export AWS_DEFAULT_REGION=us-east-1 | Set AWS region environment variable

🧠 Key Learnings
### Terraform uses a declarative model — you describe what you want, not how to create it.

### Always version-control your .tf , .terraform, .lock, .hcl files (but exclude the .terraform folder)
### Use remote backends (S3 + DynamoDB) for collaboration and state locking
### Always destroy unused resources to prevent AWS billing charges
### Keep configurations modular and reusable by separating providers, variables, and outputs into separate files