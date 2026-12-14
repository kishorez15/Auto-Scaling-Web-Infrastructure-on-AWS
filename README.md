# Auto-Scaling Web Infrastructure on AWS

## Project Overview

This project demonstrates the implementation of a highly available, fault-tolerant, and scalable web infrastructure using AWS services. It uses an Application Load Balancer (ALB) to distribute incoming traffic across multiple EC2 instances and Auto Scaling Groups (ASG) to automatically adjust the number of instances based on CPU utilization.

The infrastructure is deployed across multiple Availability Zones to improve availability and reliability.

## AWS Services Used

- Amazon EC2
- EC2 Auto Scaling Groups (ASG)
- Application Load Balancer (ALB)
- Amazon CloudWatch
- Amazon VPC
- Internet Gateway
- Security Groups
- Target Groups

## Architecture

```text
                  Internet
                     |
                     |
          Application Load Balancer
                     |
                 Target Group
                  /       \
                 /         \
            EC2 Instance  EC2 Instance
               AZ-1          AZ-2
                  \          /
                   \        /
                Auto Scaling Group
                       |
                  CloudWatch
                       |
                CPU Monitoring
```

## Project Implementation

### 1. VPC Configuration
- Created a custom VPC.
- Configured two public subnets across different Availability Zones.
- Attached an Internet Gateway.
- Configured route tables for internet connectivity.

### 2. Security Group Configuration
- Created separate security groups for ALB and EC2 instances.
- Allowed HTTP traffic through the Application Load Balancer.
- Restricted direct web access to EC2 instances.

### 3. Launch Template
- Created an EC2 Launch Template.
- Selected Amazon Linux AMI and instance type.
- Configured User Data to install and start the Apache web server automatically.
- Hosted a sample HTML webpage.

### 4. Target Group Configuration
- Created a Target Group for EC2 instances.
- Configured HTTP health checks.
- Enabled automatic health monitoring.

### 5. Application Load Balancer
- Created an internet-facing Application Load Balancer.
- Configured listeners on port 80.
- Attached the Target Group.
- Distributed incoming traffic across EC2 instances.

### 6. Auto Scaling Group
- Created an Auto Scaling Group using the Launch Template.
- Configured minimum, desired, and maximum instance capacities.
- Deployed instances across multiple Availability Zones.
- Attached the Target Group to the Auto Scaling Group.

### 7. Dynamic Scaling Policy
- Configured a Target Tracking Scaling Policy.
- Set the average CPU utilization target to 50%.
- Enabled automatic scaling based on application workload.

### 8. CloudWatch Monitoring
- Used Amazon CloudWatch to monitor EC2 CPU utilization.
- Configured monitoring for scaling activities.
- Enabled visibility into infrastructure performance.

## Testing and Validation

- Verified website accessibility through the ALB DNS name.
- Confirmed traffic distribution across EC2 instances.
- Tested automatic instance replacement after instance termination.
- Verified scaling behavior under controlled CPU load.
- Monitored instance health and scaling activities.

## Key Benefits

- High Availability
- Automatic Scaling
- Fault Tolerance
- Load Distribution
- Improved Performance
- Cost Optimization
- Automatic Instance Recovery

## Conclusion

Successfully implemented an Auto-Scaling Web Infrastructure on AWS using EC2, Auto Scaling Groups, Application Load Balancer, and CloudWatch.

This project demonstrates practical knowledge of AWS infrastructure deployment, load balancing, monitoring, high availability, and automatic scaling.
