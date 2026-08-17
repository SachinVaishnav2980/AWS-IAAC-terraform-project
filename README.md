# AWS Infrastructure Automation using Terraform

![AWS Terraform Architecture](./AWS%20Terraform%20Infra.jpg)

## 📌 Overview

This project demonstrates how to provision and manage AWS infrastructure using **Terraform (Infrastructure as Code)**.

The infrastructure is deployed inside a custom **VPC** and includes public subnets, EC2 instances, an Application Load Balancer, security groups, an Internet Gateway, routing, and an S3 bucket.

The complete infrastructure can be created, modified, and destroyed using Terraform instead of manually configuring resources through the AWS Console.

---

## 🏗️ Architecture

The project creates the following infrastructure:

- **Custom VPC**
- **2 Public Subnets** in different Availability Zones
- **Internet Gateway**
- **Route Table** with internet access
- **2 EC2 Instances (t2.micro)**
- **Application Load Balancer (ALB)**
- **Target Group** with both EC2 instances
- **Security Group** allowing HTTP and SSH
- **Amazon S3 Bucket**
- **EC2 User Data scripts** for automatic server configuration

### Traffic Flow

```text
                         Internet
                            │
                            ▼
                   Application Load
                       Balancer
                            │
                 ┌──────────┴──────────┐
                 ▼                     ▼
          EC2 Instance 1        EC2 Instance 2
          Public Subnet 1       Public Subnet 2
          us-east-1a            us-east-1b
                 │                     │
                 └──────────┬──────────┘
                            │
                            ▼
                         AWS VPC
                            │
                    Internet Gateway
                            │
                            ▼
                       Amazon S3
```

---

## 🛠️ AWS Services Used

| Service | Purpose |
|---|---|
| **VPC** | Provides an isolated AWS network |
| **Subnets** | Host the EC2 instances |
| **Internet Gateway** | Provides internet connectivity |
| **Route Table** | Routes traffic to the Internet Gateway |
| **EC2** | Hosts the web applications |
| **ALB** | Distributes incoming traffic between EC2 instances |
| **Target Group** | Registers and health-checks EC2 instances |
| **Security Group** | Controls inbound and outbound traffic |
| **S3** | Provides object storage |
| **Terraform** | Automates infrastructure provisioning |

---

## 📁 Project Structure

```text
AWS-IAAC-terraform-project/
│
├── main.tf
├── provider.tf
├── variables.tf
├── userdata.sh
├── userdata1.sh
├── .gitignore
├── AWS Terraform Infra.jpg
└── README.md
```

### Terraform Files

**`provider.tf`**

Configures the AWS provider and region.

**`variables.tf`**

Contains configurable Terraform variables such as the VPC CIDR block.

**`main.tf`**

Defines the AWS infrastructure, including:

- VPC
- Subnets
- Internet Gateway
- Route Table
- Security Group
- EC2 instances
- S3 bucket
- Application Load Balancer
- Target Group

**`userdata.sh` / `userdata1.sh`**

Shell scripts used to automatically configure the EC2 instances when they are launched.

---

## 🌐 Networking

A custom VPC is created with a configurable CIDR block.

Two public subnets are created:

```text
Subnet 1 → 10.0.0.0/24 → us-east-1a
Subnet 2 → 10.0.1.0/24 → us-east-1b
```

Both subnets are associated with a route table containing:

```text
0.0.0.0/0 → Internet Gateway
```

This provides internet connectivity to the public subnets.

---

## ⚖️ Load Balancing

An **Application Load Balancer (ALB)** distributes incoming HTTP requests between the two EC2 instances.

```text
                         Client
                           │
                           ▼
                      ALB : 80
                           │
                    ┌──────┴──────┐
                    ▼             ▼
                 EC2-1          EC2-2
                    │             │
                    └──────┬──────┘
                           ▼
                      Target Group
```

The EC2 instances are registered with the ALB target group.

The target group performs health checks and sends traffic only to healthy instances.

---

## 🔐 Security

The EC2 security group allows:

```text
HTTP → Port 80
SSH  → Port 22
```

Both rules allow IPv4 traffic.

> **Production Note:** SSH access should preferably be restricted to a trusted IP address instead of allowing `0.0.0.0/0`.

---

## 🚀 Terraform Workflow

The infrastructure follows the standard Terraform workflow:

```text
Terraform Configuration
        │
        ▼
terraform init
        │
        ▼
terraform validate
        │
        ▼
terraform plan
        │
        ▼
terraform apply
        │
        ▼
AWS Infrastructure
```

### Initialize Terraform

```bash
terraform init
```

### Validate Configuration

```bash
terraform validate
```

### Preview Changes

```bash
terraform plan
```

### Create Infrastructure

```bash
terraform apply
```

Enter:

```text
yes
```

when Terraform asks for confirmation.

### Destroy Infrastructure

To remove all resources created by Terraform:

```bash
terraform destroy
```

---

## 🎯 Key Features

- Infrastructure as Code using Terraform
- Automated AWS resource provisioning
- Custom VPC networking
- Multi-AZ public subnet deployment
- EC2 provisioning
- Application Load Balancing
- Target group health checks
- Automated EC2 configuration using User Data
- Reproducible infrastructure
- Easy infrastructure teardown

---

## 🔮 Future Improvements

- Add private subnets
- Add NAT Gateway
- Add Auto Scaling Group
- Store Terraform state remotely using S3
- Add state locking
- Enable HTTPS using AWS Certificate Manager
- Add CloudWatch monitoring
- Implement CI/CD pipeline

---

## 👨‍💻 Author

**Sachin Vaishnav**

B.Tech | Software Development | Cloud & AI

**GitHub:** [SachinVaishnav2980](https://github.com/SachinVaishnav2980)
