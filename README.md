# AWS Infrastructure Automation using Terraform

![AWS Terraform Architecture](./AWS%20Terraform%20Infra.jpg)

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

🛠️ AWS Services Used

| Service              | Purpose                                   |
| -------------------- | ----------------------------------------- |
| **VPC**              | Isolated AWS network                      |
| **Subnets**          | Host EC2 instances                        |
| **Internet Gateway** | Internet connectivity                     |
| **Route Table**      | Routes traffic to the internet            |
| **EC2**              | Hosts the web application                 |
| **ALB**              | Distributes traffic between EC2 instances |
| **Target Group**     | Registers and health-checks EC2 instances |
| **Security Group**   | Controls inbound/outbound traffic         |
| **S3**               | Object storage                            |
| **Terraform**        | Infrastructure automation                 |

📁 Project Structure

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

Terraform Files

provider.tf
Configures the AWS provider and region.

variables.tf
Contains configurable Terraform variables such as the VPC CIDR.

main.tf
Defines the AWS infrastructure including:
VPC
Subnets
Internet Gateway
Route Table
Security Group
EC2 instances
S3 bucket
Load Balancer resources

userdata.sh / userdata1.sh
Automatically configure the EC2 instances when they are launched.

🌐 Networking
A custom VPC is created with the configured CIDR block.

Two public subnets are created:

Subnet 1 → 10.0.0.0/24 → us-east-1a
Subnet 2 → 10.0.1.0/24 → us-east-1b

Both subnets are associated with a route table containing:

0.0.0.0/0 → Internet Gateway

This allows the EC2 instances to communicate with the internet.

⚖️ Load Balancing
An Application Load Balancer distributes incoming HTTP requests between the two EC2 instances.

Client
  │
  ▼
ALB : 80
  │
  ├──► EC2 Instance 1
  │
  └──► EC2 Instance 2

The EC2 instances are registered in the ALB target group.

The target group performs health checks to ensure traffic is only sent to healthy instances.

🔐 Security

The EC2 security group allows:

HTTP → Port 80
SSH  → Port 22

Both are configured for IPv4 traffic.

For production environments, SSH should preferably be restricted to a trusted IP address instead of 0.0.0.0/0.

👨‍💻 Author

Sachin Vaishnav

B.Tech | Software Development | Cloud & AI

GitHub: SachinVaishnav2980



### One important thing for your image


Since your file is named:


```text
AWS Terraform Infra.jpg

