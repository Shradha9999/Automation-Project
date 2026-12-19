# Terraform Infrastructure Automation Project

## Overview

This project demonstrates infrastructure automation using Terraform and Ansible.

The goal is to provision and configure infrastructure through Infrastructure as Code (IaC), reducing manual configuration and improving consistency.

## Technologies Used

- Terraform
- Ansible
- Azure
- Linux
- Git and GitHub

## Project Structure

- `main.tf` – Terraform infrastructure configuration.
- `outputs.tf` – Terraform output definitions.
- `modules/` – Reusable infrastructure modules.
- `ansible/` – Ansible configuration and automation files.
- `hosts` – Ansible inventory.

## Key Features

- Infrastructure provisioning using Terraform.
- Configuration management using Ansible.
- Automated server configuration.
- Reusable infrastructure configurations.

## How to Use

1. Install Terraform and Ansible.
2. Clone the repository.
3. Review the Terraform configuration.
4. Configure the required cloud credentials.
5. Run `terraform init`.
6. Run `terraform validate`.
7. Review the execution plan using `terraform plan`.

Only apply the configuration after reviewing the planned changes and confirming the required resources and costs.

## Future Improvements

- Add automated validation and testing.
- Improve infrastructure documentation.
- Introduce GitHub Actions CI/CD workflows.
- Improve security and configuration management.
