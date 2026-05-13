# Automated-Cost-Optimizer
AWS automation project that reduces cloud expenses using Lambda and CloudWatch to manage EC2 instances automatically.

# Automated Cost Optimizer

## 🎯 Purpose

The purpose of this project is to automatically reduce AWS cloud costs by monitoring and managing underutilized resources using automation.

This project helps in:

* Reducing unnecessary AWS bills
* Automatically monitoring EC2 usage
* Triggering optimization actions using AWS Lambda
* Improving cloud resource efficiency

## 🧰 AWS Services Used

* **AWS Lambda** – Used for running automated optimization scripts.
* **Amazon CloudWatch** – Used for monitoring AWS resources and triggering events.
* **Amazon EC2** – Used for managing and optimizing compute resources.

## 📸 Project Screenshots

### 1. Lambda Function
This shows the Lambda function configuration.
![Lambda](Lambda%20Create.png)

### 2. EC2 Instances
This shows the EC2 instances before optimization.
![EC2](Instances.png)

### 3. Automation Output 1
This shows successful execution of the optimizer.
![Output1](EC2_cost_optimizer-1.png)

### 4. Automation Output 2
This shows the final optimization result.
![Output2](EC2_cost_optimizer-2.png)

---

## 📂 Project Files

### Python Automation Script
[View cost_optimizer.py](cost_optimizer.py)
