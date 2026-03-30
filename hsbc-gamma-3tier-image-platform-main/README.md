#!/bin/bash

# ============================================================================
# HSBC-gamma-dev README Generator
# ============================================================================
# Generates complete project documentation with structure and implementation guide
# ============================================================================

cat > README.md << 'EOF'
#  HSBC-gamma-dev: Production-Grade 3-Tier Image Processing Platform

##  Complete Implementation Guide

This guide provides step-by-step instructions to deploy a **secure, scalable, 3-tier image processing platform** on AWS using Terraform. The architecture separates concerns into Web, App, and Storage tiers with proper network isolation, encryption, and auto-scaling.

---

## 📂 Project Structure

```
hsbc-gamma-3tier-image-platform-main/
│
├── 📄 .gitignore # Git ignore rules
├── 📄 .gitlab-ci.yml # GitLab CI/CD pipeline config
├── 📄 .terraform.lock.hcl # Terraform dependency lock file
├── 📄 complete-configuration.txt # Complete Terraform config backup
├── 📄 main.tf # Root Terraform configuration
├── 📄 outputs.tf # Terraform output definitions
├── 📄 print_project.sh # Project information script
├── 📄 project_tracker.sh # Project tracking utility
├── 📄 providers.tf # AWS provider configuration
├── 📄 README.md # Project documentation
├── 📄 terraform.tfstate # Terraform state file
├── 📄 terraform.tfstate.backup # Terraform state backup
├── 📄 terraform.tfvars # Environment variables
├── 📄 variables.tf # Input variable definitions
│
├── 📁 .terraform/ # Terraform working directory
│ ├── 📁 modules/ # Cached modules
│ │ └── 📄 modules.json # Module metadata
│ │
│ └── 📁 providers/ # Provider plugins
│ └── 📁 registry.terraform.io/
│ └── 📁 hashicorp/
│ └── 📁 aws/
│ └── 📁 6.31.0/
│ └── 📁 windows_amd64/
│ ├── 📄 LICENSE.txt
│ └── 📄 terraform-provider-aws_v6.31.0_x5.exe
│
└── 📁 modules/ # Reusable Terraform modules
│
├── 📁 alb/ # Application Load Balancer module
│ ├── 📄 main.tf # ALB, target groups, listeners
│ ├── 📄 outputs.tf # ALB outputs (DNS, ARNs)
│ └── 📄 variables.tf # ALB input variables
│
├── 📁 app/ # App Tier module (backend)
│ ├── 📄 asg.tf # Auto Scaling Group configuration
│ ├── 📄 launch_template.tf # EC2 launch template
│ ├── 📄 outputs.tf # App tier outputs
│ ├── 📄 user_data.sh # Bootstrap script for Flask API
│ └── 📄 variables.tf # App tier variables
│
├── 📁 monitoring/ # CloudWatch monitoring module
│ ├── 📄 alarms.tf # CloudWatch alarms
│ ├── 📄 cloudwatch.tf # CloudWatch metrics
│ ├── 📄 logs.tf # CloudWatch log groups
│ ├── 📄 user_data.sh # CloudWatch agent config
│ └── 📄 variables.tf # Monitoring variables
│
├── 📁 s3/ # S3 Storage module
│ ├── 📄 buckets.tf # S3 bucket resources
│ ├── 📄 kms.tf # KMS key configuration
│ ├── 📄 lifecycle.tf # Lifecycle rules & policies
│ ├── 📄 outputs.tf # S3 outputs (ARNs)
│ ├── 📄 test-upload.html # Test upload page
│ └── 📄 variables.tf # S3 variables
│
├── 📁 security/ # Security module
│ ├── 📄 iam.tf # IAM roles & instance profiles
│ ├── 📄 outputs.tf # Security outputs (SG IDs)
│ ├── 📄 sg.tf # Security groups
│ └── 📄 variables.tf # Security variables
│
├── 📁 vpc/ # VPC Networking module
│ ├── 📄 main.tf # VPC, subnets, NAT, IGW
│ ├── 📄 outputs.tf # VPC outputs (IDs)
│ └── 📄 variables.tf # VPC variables
│
└── 📁 web/ # Web Tier module (frontend)
├── 📄 asg.tf # Auto Scaling Group configuration
├── 📄 launch_template.tf # EC2 launch template
├── 📄 output.tf # Web tier outputs
├── 📄 user_data.sh # Bootstrap script for web server
└── 📄 variables.tf # Web tier variables
```


### Module Descriptions

| Module | Purpose | Key Resources | Resource Count |
|--------|---------|---------------|----------------|
| **vpc** | Network infrastructure | VPC, Subnets (4), IGW, NAT Gateway, Route Tables | 11 |
| **security** | Security controls | Security Groups (3), IAM Roles (2), Instance Profiles (2), Policies | 12 |
| **s3** | Storage layer | S3 Buckets (2), KMS Key, Lifecycle Rules, Bucket Policies | 9 |
| **alb** | Load balancing | Application Load Balancer, Target Groups (2), Listener, Rule | 4 |
| **web** | Frontend tier | Launch Template, Auto Scaling Group | 3 |
| **app** | Backend tier | Launch Template, Auto Scaling Group | 3 |
| **monitoring** | Observability | CloudWatch Log Groups (2), Alarms (3) | 7 |
| **Total** | | | **53** |

---

##  Project Objectives

By the end of this guide, you will have:

 **53+ Terraform resources** deployed in AWS  
 **Fully functional 3-tier architecture** with network isolation  
 **Auto-scaling** across multiple Availability Zones  
 **KMS encryption** for all S3 data  
 **Least privilege IAM** with instance profiles  
 **Path-based routing** with Application Load Balancer  
 **Comprehensive monitoring** with CloudWatch

---

##  Prerequisites

### 1. AWS Account Setup

```bash
# Install AWS CLI
# Download from: https://aws.amazon.com/cli/

# Configure AWS credentials
aws configure
# Enter:
# AWS Access Key ID: [your-access-key]
# AWS Secret Access Key: [your-secret-key]
# Default region name: eu-north-1
# Default output format: json

# Verify configuration
aws sts get-caller-identity

# Optional: Create a named profile for Terraform
aws configure --profile terraform
```


# Terraform installation
# Download Terraform v1.0+
# https://www.terraform.io/downloads
```bash
# Verify installation
terraform --version


# Clone Repository
git clone <your-repository-url>
cd hsbc-gamma-3tier-image-platform-main

# Step 1: Configure Variables
# ============================================
# Global Settings
# ============================================
project_name = "hsbc-gamma-dev"
environment  = "dev"
aws_region   = "eu-north-1"

# ============================================
# Networking
# ============================================
vpc_cidr = "10.0.0.0/16"

azs = [
  "eu-north-1a",
  "eu-north-1b"
]

public_subnets = [
  "10.0.1.0/24",
  "10.0.2.0/24"
]

private_subnets = [
  "10.0.3.0/24",
  "10.0.4.0/24"
]

# ============================================
# Application Ports
# ============================================
web_port = 80
app_port = 5000

# ============================================
# S3 Buckets
# ============================================
raw_images_bucket_name       = "hsbc-gamma-dev-raw-images"
processed_images_bucket_name = "hsbc-gamma-dev-processed-images"

# ============================================
# EC2 Configuration
# ============================================
web_instance_type = "t3.micro"
app_instance_type = "t3.micro"

# ============================================
# Auto Scaling
# ============================================
web_desired_capacity = 2
web_min_size         = 1
web_max_size         = 3

app_desired_capacity = 2
app_min_size         = 1
app_max_size         = 3

# ============================================
# AMI ID (Amazon Linux 2023 in eu-north-1)
# ============================================
# Find latest with: aws ec2 describe-images --owners amazon --filters "Name=name,Values=al2023-ami-2023.*-x86_64" --query 'Images[*].[ImageId,CreationDate]' --output text | sort -k2 -r | head -1
ami_id = "ami-0aaa636894689fa47"
```
---
---

# Step 2: Initialize Terraform

# Initialize Terraform (downloads providers)
```bash
terraform init

# Expected output:
# Initializing modules...
# Initializing provider plugins...
# Terraform has been successfully initialized!
```
```bash
# Step 3: fmt
# Format Terraform code    
terraform fmt -recursive
# Expected output:
# All Terraform files are formatted correctly.
```
```bash
# Step 4: Validate
# Validate Terraform configuration
terraform validate
# Expected output:
# Success! The configuration is valid.
```
```bash
# Step 3: Review Infrastructure Plan
bash
# See what will be created
terraform plan
```
```bash

# Expected output shows 53 resources to add:
# Plan: 53 to add, 0 to change, 0 to destroy.
```

# Step 6: Apply
# Apply the Terraform configuration
```bash
terraform apply "tfplan"
# Expected output:
# Terraform will perform the following actions:
# [list of resources to be created]
# Do you want to perform these actions? (yes/no): yes
# Apply complete! Resources: 53 added, 0 changed, 0 destroyed.
```
# Expected output
#Expected Outputs:
```bash
Outputs:

alb_dns_name = "hsbc-gamma-dev-alb-50807543.eu-north-1.elb.amazonaws.com"
app_asg_name = "app-asg"
kms_key_arn = "arn:aws:kms:eu-north-1:211125430491:key/bb2beb00-4920-44e4-8ea6-6fb2a554b0e8"
processed_bucket_arn = "arn:aws:s3:::hsbc-gamma-dev-processed-images"
raw_bucket_arn = "arn:aws:s3:::hsbc-gamma-dev-raw-images"
web_asg_name = "web-asg"
```
```bash
# Step 7: Verify Deployment
# Use AWS Console or CLI to verify resources
# Example: Check VPC
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=hsbc
-gamma-dev-vpc"
```
---

# Step 5: Test Your Application
# Access the ALB DNS name in a browser
```bash
http://hsbc-gamma-dev-alb-50807543.eu-north-1.elb.amazonaws.com

```
[Image: Web Interface Screenshot - Add your screenshot here]

# Verify Processing
```bash
# Check raw bucket for uploaded images
aws s3 ls s3://hsbc-gamma-dev-raw-images/

# Check processed bucket for processed versions
aws s3 ls s3://hsbc-gamma-dev-processed-images/

# Expected output shows:
# thumbnail-uuid.jpg
# small-uuid.jpg
# medium-uuid.jpg
# large-uuid.jpg
```
---
# Step 6: Monitor Your Infrastructure
# 6.1 View CloudWatch Logs
```bash
# View app tier logs
aws logs tail /hsbc-gamma/app --since 1h --follow

# View web tier logs
aws logs tail /hsbc-gamma/web --since 1h --follow
```
# 6.2 Check Auto Scaling Status
```bash
# Check web tier instances
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names web-asg

# Check app tier instances
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names app-asg

# 6.3 Monitor ALB Health
```bash
# Check target group health
aws elbv2 describe-target-health \
  --target-group-arn $(aws elbv2 describe-target-groups \
    --names hsbc-gamma-dev-alb-web-tg \
    --query 'TargetGroups[0].TargetGroupArn' \
    --output text)
    ```
    [Image: CloudWatch Dashboard Screenshot - Add your screenshot here]

    # Step 7: Test Failure Scenarios
    ```bash 
    # Install stress tool on app instance
aws ssm send-command \
  --document-name "AWS-RunShellScript" \
  --targets "Key=tag:Name,Values=app-asg-instance" \
  --parameters 'commands=["sudo yum install -y stress", "sudo stress --cpu 4 --timeout 120"]'
      ```
      [Image: Auto Scaling Dashboard Screenshot - Add your screenshot here]

      # Step 8: Security Validation
      # 8.1 Verify S3 Encryption
        ```bash
        # Check bucket encryption
aws s3api get-bucket-encryption \
  --bucket hsbc-gamma-dev-raw-images

# Expected output shows KMS encryption enabled
 ```

# 8.2 Verify Public Access Block
# Check public access block
```bash
aws s3api get-public-access-block \
  --bucket hsbc-gamma-dev-raw-images

# Expected output shows all blocks enabled
 ```

 # 8.3 Verify Security Groups
```bash
# Check web tier security group (should only allow ALB)
aws ec2 describe-security-groups \
  --group-names hsbc-gamma-dev-web-sg \
  --query 'SecurityGroups[0].IpPermissions'

# Expected: Only port 80 from ALB security group
   ```
   # Step 9: View Architecture Diagram
    ![Architecture Diagram](c:\Users\NTSEZE NELVIS\Desktop\Devops-Projects-space\HSBC-GAMMA-3TIER-APP.png)
    ---

#  Step 10: Clean Up Resources
# To avoid ongoing charges, destroy all resources when done:
```bash
# Destroy all infrastructure
terraform destroy -auto-approve

# Verify resources are deleted
aws s3 ls | grep hsbc-gamma-dev
aws ec2 describe-instances --filters "Name=tag:Name,Values=*hsbc*"
aws elbv2 describe-load-balancers --names hsbc-gamma-dev-alb
``` 

# Cost Breakdown
---

##  Cost Breakdown

Understanding the cost implications of your infrastructure is crucial for budget planning and optimization. Below is a detailed breakdown of the monthly costs for this 3-tier architecture.

| Service | Configuration | Estimated Monthly Cost | Cost Driver |
|---------|--------------|----------------------|-------------|
| **EC2 Instances** | 2-6 t3.micro instances | $15-45 | Auto-scaling based on CPU utilization |
| **Application Load Balancer** | 1 ALB + 2 target groups | $20-25 | Hourly rate + LCU charges |
| **NAT Gateway** | 1 NAT Gateway (always on) | $32-35 | $0.045/hour + data processing fees |
| **S3 Storage** | Raw + Processed buckets | $5-15 | Storage tier + API requests |
| **KMS** | Customer-managed key | $1-2 | $1/month/key + $0.03/10k requests |
| **CloudWatch** | Logs + Metrics + Alarms | $3-5 | Log ingestion + custom metrics |
| **Data Transfer** | Inbound/Outbound traffic | $10-20 | Internet egress costs |
| **Total Estimated** | | **$86-147/month** | |

###  Cost Optimization Tips

| Optimization | Potential Savings | Implementation |
|-------------|------------------|----------------|
| **Switch to Graviton (t4g)** | 20% | Use ARM-based instances for better price/performance |
| **Reserved Instances** | 40-60% | Commit to 1-year term for steady-state workloads |
| **S3 Intelligent-Tiering** | 30-50% | Automatic tiering for unpredictable access patterns |
| **CloudFront CDN** | 50% on egress | Cache images at edge locations |
| **NAT Gateway Alternatives** | $20-30 | Use VPC endpoints for S3 to reduce NAT traffic |

###  Sample Calculation (2 instances each tier)
| Service | Configuration | Monthly Cost |
|---------|--------------|----------------|
EC2: 4 × $8.76 = $35.04
ALB: $0.0225/h × 730h = $16.43
NAT: $0.045/h × 730h = $32.85
S3: Estimated = $8.00
KMS: $1.00 + operations = $1.50
CW: Logs + metrics = $4.00
Data: Estimated = $15.00
─────────────────────────────────
Total: $112.82/month


*[Image: Cost Explorer Dashboard - Add your cost visualization here]*

---

##  Troubleshooting Guide

### Issue 1: Can't Access Web UI

**Symptoms:** Browser shows "Unable to connect" or connection timeout

**Diagnostic Commands:**
```bash
# Check ALB DNS is correct
terraform output alb_dns_name

# Verify ALB is active
aws elbv2 describe-load-balancers \
  --names hsbc-gamma-dev-alb \
  --query 'LoadBalancers[0].State.Code'

# Check security groups
aws ec2 describe-security-groups \
  --group-names hsbc-gamma-dev-alb-sg \
  --query 'SecurityGroups[0].IpPermissions'

# Test ALB endpoint
curl -I http://$(terraform output -raw alb_dns_name)

# Expected: HTTP 200 OK
```
---

---

##  Support & Resources

### Official Documentation

| Resource | Link | Purpose |
|----------|------|---------|
| **Terraform AWS Provider** | [registry.terraform.io/providers/hashicorp/aws](https://registry.terraform.io/providers/hashicorp/aws/latest/docs) | Complete resource documentation with examples |
| **AWS 3-Tier Architecture** | [aws.amazon.com/architecture/3-tier](https://aws.amazon.com/architecture/3-tier/) | Best practices and architectural patterns |
| **IAM Instance Profiles** | [docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_switch-role-ec2_instance-profiles.html) | EC2 IAM role configuration guide |
| **Flask Documentation** | [flask.palletsprojects.com](https://flask.palletsprojects.com/) | Web framework reference and API |
| **Pillow Documentation** | [pillow.readthedocs.io](https://pillow.readthedocs.io/) | Image processing library documentation |
| **Auto Scaling Groups** | [docs.aws.amazon.com/autoscaling/ec2/userguide/](https://docs.aws.amazon.com/autoscaling/ec2/userguide/) | ASG configuration and best practices |
| **Application Load Balancer** | [docs.aws.amazon.com/elasticloadbalancing/latest/application/](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/) | ALB features and troubleshooting |
| **CloudWatch Logs** | [docs.aws.amazon.com/AmazonCloudWatch/latest/logs/](https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/) | Logging and monitoring guide |
| **AWS KMS** | [docs.aws.amazon.com/kms/latest/developerguide/](https://docs.aws.amazon.com/kms/latest/developerguide/) | Key management and encryption |

---

### Useful Commands Reference

#### Infrastructure Management Commands

```bash
# Terraform Operations
terraform init                                      # Initialize working directory
terraform validate                                  # Validate configuration syntax
terraform plan                                      # Preview changes
terraform apply -auto-approve                       # Apply infrastructure changes
terraform destroy -auto-approve                     # Destroy all resources
terraform output                                    # View all output values
terraform output -raw alb_dns_name                  # Get specific output as string
terraform refresh                                   # Update state with real resources
terraform state list                               # List all managed resources
terraform state show aws_instance.example          # Show specific resource details
terraform graph | dot -Tpng > graph.png            # Generate dependency graph

# State Management (Production)
terraform state mv aws_instance.old aws_instance.new # Move resource in state
terraform state rm aws_instance.to_remove           # Remove resource from state
terraform import aws_instance.example i-12345678    # Import existing resource
```




