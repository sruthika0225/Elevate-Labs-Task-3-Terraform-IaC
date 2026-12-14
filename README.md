# Task 3 – Infrastructure as Code (IaC) with Terraform

## Objective
Provision a local Docker container using Terraform.

## Tools Used
- Terraform v1.16.4
- Docker Desktop
- Nginx

## Project Description
This project demonstrates Infrastructure as Code (IaC) using Terraform. The Docker provider is used to download an Nginx image and provision a Docker container.

## Configuration
- Container Name: terraform-nginx
- Docker Image: nginx:latest
- Internal Port: 80
- External Port: 8081

## Implementation Steps
1. Configured the Docker provider in Terraform.
2. Created the Nginx Docker image resource.
3. Created the Docker container resource.
4. Initialized Terraform using `terraform init`.
5. Validated the configuration using `terraform validate`.
6. Reviewed infrastructure changes using `terraform plan`.
7. Provisioned infrastructure using `terraform apply`.
8. Verified the Nginx server at http://localhost:8081.
9. Inspected resources using Terraform state commands.
10. Removed infrastructure using `terraform destroy`.

## Commands Used
```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform state list
terraform state show docker_container.nginx_container
terraform destroy
```

## Result
Successfully provisioned and verified an Nginx Docker container using Terraform. Infrastructure was subsequently destroyed successfully.

## Screenshots
Refer to the screenshots folder for execution evidence.

## Conclusion
This task provided practical experience with Infrastructure as Code, Terraform providers, resource provisioning, state management, and infrastructure cleanup.