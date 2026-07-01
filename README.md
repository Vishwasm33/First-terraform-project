# 🚀 First Terraform Project

This repository contains my first Terraform project, created as part of my DevOps learning journey. The project demonstrates the fundamentals of **Infrastructure as Code (IaC)** using Terraform to provision AWS infrastructure.

## 📖 About the Project

Terraform is an open-source Infrastructure as Code (IaC) tool developed by HashiCorp that enables you to define, provision, and manage cloud infrastructure using declarative configuration files.

This project covers the basic Terraform workflow, including:

- Installing Terraform
- Configuring the AWS Provider
- Initializing Terraform
- Creating AWS resources
- Reviewing execution plans
- Applying infrastructure changes
- Destroying infrastructure when no longer needed

---

## 🛠️ Technologies Used

- Terraform
- AWS
- HCL (HashiCorp Configuration Language)
- AWS CLI
- Ubuntu/Linux

---

## 📂 Project Structure

```
First-terraform-project/
│
├── main.tf              # Main Terraform configuration
├── provider.tf          # AWS Provider configuration (if separated)
├── variables.tf         # Input variables (if available)
├── outputs.tf           # Output values (if available)
├── terraform.tfvars     # Variable values (optional)
├── .gitignore
└── README.md
```

> *The exact file structure may vary depending on the project.*

---

## ⚙️ Prerequisites

Before running this project, make sure you have:

- AWS Account
- AWS CLI installed and configured
- Terraform installed
- IAM User with appropriate permissions

Verify installations:

```bash
terraform version
aws --version
```

Configure AWS credentials:

```bash
aws configure
```

---

## 🚀 Terraform Workflow

### 1. Clone the Repository

```bash
git clone https://github.com/Vishwasm33/First-terraform-project.git

cd First-terraform-project
```

---

### 2. Initialize Terraform

```bash
terraform init
```

This downloads the required provider plugins and initializes the working directory.

---

### 3. Validate Configuration

```bash
terraform validate
```

---

### 4. Format Terraform Files

```bash
terraform fmt
```

---

### 5. Preview Infrastructure Changes

```bash
terraform plan
```

Terraform shows what resources will be created, modified, or destroyed.

---

### 6. Create Infrastructure

```bash
terraform apply
```

To skip confirmation:

```bash
terraform apply -auto-approve
```

---

### 7. View Terraform State

```bash
terraform show
```

or

```bash
terraform state list
```

---

### 8. Destroy Infrastructure

```bash
terraform destroy
```

To skip confirmation:

```bash
terraform destroy -auto-approve
```

---

## 📚 Terraform Commands Used

| Command | Description |
|----------|-------------|
| `terraform init` | Initialize Terraform project |
| `terraform validate` | Validate configuration |
| `terraform fmt` | Format configuration files |
| `terraform plan` | Preview infrastructure changes |
| `terraform apply` | Create or update infrastructure |
| `terraform show` | Display Terraform state |
| `terraform state list` | List managed resources |
| `terraform destroy` | Remove created infrastructure |

---

## 📸 Learning Outcomes

Through this project, I learned:

- Infrastructure as Code (IaC)
- Terraform lifecycle
- AWS Provider configuration
- Resource creation using HCL
- Terraform state management
- Infrastructure provisioning on AWS
- Terraform best practices

---

## 📌 Future Improvements

- Use Terraform Variables
- Create reusable Modules
- Configure Remote State
- Implement State Locking
- Add Multiple AWS Resources
- Deploy a complete VPC
- Launch EC2 instances
- Provision S3 Buckets
- Create Security Groups

---

## 👨‍💻 Author

**Vishwas M**

DevOps & Cloud Enthusiast

- GitHub: https://github.com/Vishwasm33

---

## ⭐ If you found this project useful

Give this repository a ⭐ on GitHub to support my learning journey!
