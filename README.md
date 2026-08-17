# AWS Infrastructure Automation using Terraform

![AWS Terraform Architecture](./AWS%20Terraform%20Infra.jpg)
- <img width="996" height="716" alt="AWS Terraform Infra" src="https://github.com/user-attachments/assets/80110fd9-a459-44cf-a5c4-b0bc89d7b1d2" />

## 📌 Overview

This project demonstrates how to provision and manage a complete AWS infrastructure using **Terraform (Infrastructure as Code)**.

The infrastructure is deployed in a custom **VPC** and includes public subnets, EC2 instances, an Application Load Balancer, security groups, an Internet Gateway, routing, and an S3 bucket.

The entire infrastructure can be created, modified, and destroyed using Terraform instead of manually configuring resources through the AWS Console.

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
- EC2 instances configured using **User Data scripts**


Traffic flow:

```text
                    Internet
                       │
                       ▼
              Application Load
                  Balancer
                       │
              ┌────────┴────────┐
              ▼                 ▼
        EC2 Instance 1     EC2 Instance 2
        Public Subnet 1    Public Subnet 2
        us-east-1a         us-east-1b
              │                 │
              └────────┬────────┘
                       ▼
                    AWS VPC
                       │
                 Internet Gateway
                       │
                    Amazon S3
