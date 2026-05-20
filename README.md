\# Terraform AWS Infrastructure Project



\## Overview



This project uses Terraform to create AWS infrastructure as code.



The infrastructure includes:



\* VPC

\* Subnet

\* Internet Gateway

\* Route Table

\* Security Group

\* EC2 Instance



The same Terraform code is reused for multiple environments using variable files and separate state files.



\---



\## Files Structure



\* provider.tf → AWS provider configuration

\* variables.tf → Terraform variables

\* networking.tf → VPC, subnet, routing and security group

\* instances.tf → EC2 instance and SSH key

\* outputs.tf → Outputs such as public IP

\* environments/dev.tfvars → Development environment values

\* environments/prod.tfvars → Production environment values



\---



\## Terraform Commands



\### Initialize Terraform



```bash

terraform init

```



\### Preview Infrastructure



```bash

terraform plan

```



\### Deploy DEV Environment



```bash

terraform apply -state="dev.tfstate" -var-file="environments/dev.tfvars"

```



\### Deploy PROD Environment



```bash

terraform apply -state="prod.tfstate" -var-file="environments/prod.tfvars"

```



\### Destroy Infrastructure



```bash

terraform destroy -state="dev.tfstate" -var-file="environments/dev.tfvars"



terraform destroy -state="prod.tfstate" -var-file="environments/prod.tfvars"

```



\---



\## What I Learned



\* Infrastructure as Code (IaC)

\* Terraform providers and resources

\* Variables and tfvars files

\* State management

\* Environment separation

\* Reusable infrastructure

\* AWS networking basics



