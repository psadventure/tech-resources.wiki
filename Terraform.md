# Terraform Learning Guide

## Overview

**Terraform** is an open-source **Infrastructure as Code (IaC)** tool developed by HashiCorp.  
It allows you to define, provision, and manage cloud infrastructure using declarative configuration files.

🔗 **Official Documentation:** [Terraform Introduction](https://developer.hashicorp.com/terraform/intro)

---
[Install Terraform ](https://developer.hashicorp.com/terraform/install)

## 🧭 Project Setup

```bash
prafullshukla@macbookpro AI-workshop % cd terraform/learning 
prafullshukla@macbookpro learning % ls -a 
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

<h2 data-start="3134" data-end="3158">✅ Summary of Commands</h2>
<div class="-mx-6"><div tabindex="-1" class="group flex w-full max-w-full overflow-x-auto overscroll-x-contain px-6">
Command | Description
-- | --
terraform init | Initialize Terraform and download providers
terraform plan | Preview infrastructure changes
terraform apply | Create or modify infrastructure
terraform destroy | Remove managed resources
export AWS_DEFAULT_REGION=us-east-1 | Set AWS region environment variable

</div></div>
<hr data-start="3523" data-end="3526">
<h2 data-start="3528" data-end="3547">🧠 Key Learnings</h2>
<ul data-start="3549" data-end="4032">
<li data-start="3549" data-end="3647">
<p data-start="3551" data-end="3647">Terraform uses a <strong data-start="3568" data-end="3583">declarative</strong> model — you describe <em data-start="3605" data-end="3611">what</em> you want, not <em data-start="3626" data-end="3631">how</em> to create it.</p>
</li>
<li data-start="3648" data-end="3761">
<p data-start="3650" data-end="3761">Always <strong data-start="3657" data-end="3676">version-control</strong> your <code data-start="3682" data-end="3687">.tf</code> and <code data-start="3692" data-end="3713">.terraform.lock.hcl</code> files (but exclude the <code data-start="3737" data-end="3750">.terraform/</code> folder).</p>
</li>
<li data-start="3762" data-end="3842">
<p data-start="3764" data-end="3842">Use <strong data-start="3768" data-end="3787">remote backends</strong> (S3 + DynamoDB) for collaboration and state locking.</p>
</li>
<li data-start="3843" data-end="3914">
<p data-start="3845" data-end="3914">Always <strong data-start="3852" data-end="3880">destroy unused resources</strong> to prevent AWS billing charges.</p>
</li>
<li data-start="3915" data-end="4032">
<p data-start="3917" data-end="4032">Keep configurations modular and reusable by separating providers, variables, and outputs into separate <code data-start="4020" data-end="4025">.tf</code> files.</p>
</li>
</ul>
<hr data-start="4034" data-end="4037">
<p data-start="4039" data-end="4098"><strong data-start="4039" data-end="4050">Author:</strong> Prafull Shukla<br data-start="4065" data-end="4068">
<strong data-start="4068" data-end="4085">Last Updated:</strong> October 2025</p>
