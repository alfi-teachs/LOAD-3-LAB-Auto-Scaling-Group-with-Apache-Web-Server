
# LAB: Auto Scaling Group with Apache Web Server (AWS)

This lab builds a fully automated setup where EC2 instances launch with Apache and scale based on CPU usage.

# 🧩 Step 1: Create AMI from Existing EC2 (Optional but Recommended)

If you already have a configured instance:

Go to EC2 Dashboard

Select your instance

Click Actions → Image → Create Image

Give name: MyApacheAMI

Click Create Image

Wait until AMI status = Available

# 🧩 Step 2: Create Launch Template

Go to EC2 → Launch Templates

Click Create launch template

Basic Details

Name: Apache-LT

Version description: v1

AMI
Click Browse AMIs

Select My AMI → choose your created AMI

(Or directly use Amazon Linux if no AMI)

Instance Type

Select: t2.micro

Key Pair

Select your key pair

Network Settings
Keep default VPC

Security Group:
Allow SSH (22) → Anywhere
Allow HTTP (80) → Anywhere

# 🧩 Step 3: Add User Data (Very Important)

This installs Apache automatically when instance launches:

#!/bin/bash

yum update -y

yum install httpd -y

systemctl start httpd

systemctl enable httpd

echo "Welcome to AWS website" > /var/www/html/index.html

# 🧩 Step 4: Advanced Settings

Detailed CloudWatch Monitoring → ✅ Enable

Now click Create Launch Template

# 🧩 Step 5: Create Auto Scaling Group (ASG)

Go to EC2 → Auto Scaling Groups

Click Create Auto Scaling Group

Basic Configuration

Name: Apache-ASG

Launch Template: Apache-LT

Version: 1

Network
VPC: Default

Availability Zones: Select all AZs

AZ Distribution
Select: Balanced best effort

Load Balancing
Select: ❌ No Load Balancer (for this lab)

Health Check
Health Check Type: EC2

Health Check Grace Period: 60 seconds

# 🧩 Step 6: Set Capacity

Desired Capacity: 2

Minimum Capacity: 1

Maximum Capacity: 3


# 🧩 Step 7: Configure Scaling Policy

Choose:

Target Tracking Policy

Metric: Average CPU Utilization

Target Value: 50%

Instance Warm-up: 100 seconds

# 👉 Meaning:

If CPU > 50% → scale OUT (add instance)

If CPU < 50% → scale IN (remove instance)

# 🧩 Step 8: Additional Settings

Instance Maintenance Policy → None

Notifications (SNS) → Skip

Tags → Optional (e.g., Name = Apache-ASG)

Click Create Auto Scaling Group

# 🧪 Step 9: Verify Setup

Go to EC2 Instances

You should see 2 instances running

Copy Public IP

Open browser:
http://<public-ip>

You should see:

Welcome to AWS website

# 🔥 Step 10: Test Auto Scaling

Increase CPU Load

SSH into one instance:
```bash
sudo yum install stress -y
```
```bash
stress --cpu 2 --timeout 300
```

# What happens:

CPU increases

ASG detects >50%

New instance launches automatically 🚀

# 🧠 What You Learned

Launch Template = Blueprint for EC2

ASG = Automatically manages instances

User Data = Boot-time automation

Scaling Policy = Controls cost + performance

# ⚠️ Common Mistakes (Avoid These)
❌ Wrong AMI selected
❌ Security group missing HTTP (80)
❌ User data syntax incorrect
❌ No internet access in subnet
❌ Forgetting to enable monitoring

