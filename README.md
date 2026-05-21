# Terraform AWS Modules

This repository contains reusable Terraform modules for provisioning AWS infrastructure resources such as VPCs, Subnets, Internet Gateways, and EC2 instances.

---

# Project Overview

This project demonstrates:

- Terraform modular architecture
- AWS infrastructure provisioning
- Reusable Terraform modules
- Infrastructure as Code (IaC)
- Environment-based deployment (Dev & Prod)

---

# Technologies Used

- Terraform
- AWS
- GitHub
- VS Code

---

# Project Structure

```bash
terraform-aws-modules/
│
├── demo-1/
│   ├── main.tf
│   ├── terraform.tfstate
│   ├── terraform.tfstate.backup
│   ├── .terraform.lock.hcl
│   ├── modules/
│   │   └── vpc/
│   │       ├── main.tf
│   │       ├── variables.tf
│   │       └── outputs.tf
│
├── EC2-DEMO/
│   ├── main.tf
│   └── variables.tf
│
└── README.md