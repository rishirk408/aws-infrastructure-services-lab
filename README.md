# AWS Infrastructure and Services Lab

This repository contains a hands-on AWS infrastructure lab project where multiple AWS services were implemented, tested, validated, and documented. The project covers networking, compute, storage, monitoring, DNS, security, scaling, and serverless logging.

## Project Summary

The lab was designed to simulate a real-world AWS environment with both public and private resources. The implementation included a custom VPC, public and private EC2 instances, bastion-based access, NAT Gateway, Application Load Balancer, Auto Scaling Group, VPC peering, S3 lifecycle management, CloudFront distribution, CloudWatch alarms, Parameter Store, Secrets Manager, Route 53 DNS routing, and Lambda logging to CloudWatch.

## Services Used

- Amazon VPC
- Amazon EC2
- Internet Gateway
- NAT Gateway
- Security Groups
- Route Tables
- Bastion Host
- Application Load Balancer
- Auto Scaling Group
- Amazon S3
- Amazon CloudFront
- Amazon CloudWatch
- AWS Systems Manager Parameter Store
- AWS Secrets Manager
- Amazon Route 53
- AWS Lambda
- Amazon SNS
- VPC Peering

## Tasks Completed

### Lab 1: AWS Infrastructure and Services Lab
- Created a custom VPC with 2 public and 2 private subnets
- Deployed an Apache web server in a public EC2 instance
- Launched a private EC2 instance and accessed it through a bastion host
- Configured NAT Gateway for private subnet outbound internet access
- Deployed an application in a private instance and exposed it using an Application Load Balancer
- Created an Auto Scaling Group with 2 instances and tested scale-out behavior up to 4 instances using CPU stress
- Validated ASG self-healing by terminating an instance and verifying automatic replacement
- Created a second VPC and enabled VPC peering
- Deployed EC2 instances in both VPCs and tested connectivity
- Created an S3 lifecycle policy to transition objects between storage classes
- Created a CloudFront distribution to serve content from S3
- Configured Route 53 hosted zone and mapped a custom domain to the ALB
- Created a CloudWatch CPU alarm and forced it into `In alarm` state
- Stored and retrieved values using Parameter Store and Secrets Manager
- Launched EC2 instances in different AWS regions and tested Route 53 routing policies including simple, weighted, and latency routing

### Lab 2: CloudWatch Logs Using Lambda
- Created a Lambda function using Python
- Added custom logging statements using the Python logging module
- Configured the Lambda execution role with CloudWatch logging permissions
- Invoked the Lambda function with a test event
- Verified log group, log stream, and log events in CloudWatch Logs
- Confirmed end-to-end logging flow from Lambda to CloudWatch Logs

## Architecture Highlights

The main lab environment included:
- a custom VPC spanning two Availability Zones
- public subnets for internet-facing resources
- private subnets for internal application resources
- bastion host access for administrative control
- NAT Gateway for private outbound connectivity
- ALB for application traffic distribution
- Auto Scaling Group for elasticity and self-healing
- Route 53 for DNS routing
- CloudFront for CDN delivery
- CloudWatch for monitoring and logs
- secure secret and parameter storage using AWS-native services

## Key Validations Performed

- Public web application access through EC2 public IP
- Private server access through bastion host
- Private application access through ALB
- Auto Scaling scale-out under CPU load
- Auto Scaling replacement of terminated instance
- VPC peering communication between two VPCs
- S3 lifecycle policy configuration
- CloudFront access to S3-hosted content
- CloudWatch alarm state transition to `In alarm`
- Secure parameter and secret retrieval through AWS CLI
- Route 53 weighted and latency-based routing to different regions
- Lambda execution logs visible in CloudWatch Logs

## Troubleshooting and Learnings

Some real issues were encountered and resolved during implementation:

- Apache installation initially failed on the private instance because the subnet had no outbound internet path
- one private subnet route table was missing the NAT route, which affected ASG instance package access
- bastion SSH access failed temporarily after a Wi-Fi restart changed the public IP address
- Auto Scaling did not scale out at first because the dynamic scaling policy was missing
- weighted Route 53 testing was affected by DNS resolver caching, which required testing with different resolvers

These issues improved practical understanding of:
- route tables and subnet associations
- NAT Gateway dependency for private instances
- security group IP-based access control
- ASG target tracking behavior
- Route 53 DNS resolver behavior and caching

## Repository Structure

```text
aws-infrastructure-services-lab/
│
├── README.md
├── docs/
│   ├── aws_lab_documentation.docx
│   └── lab2_lambda_cloudwatch_logs_documentation.docx
│
├── architecture/
│   └── architecture-diagram.png
│
└── notes/
    └── useful-commands.md

# AWS Infrastructure and Services Lab

This repository contains a hands-on AWS infrastructure lab project where multiple AWS services were implemented, tested, validated, and documented. The project covers networking, compute, storage, monitoring, DNS, security, scaling, and serverless logging.

## Project Summary

The lab was designed to simulate a real-world AWS environment with both public and private resources. The implementation included a custom VPC, public and private EC2 instances, bastion-based access, NAT Gateway, Application Load Balancer, Auto Scaling Group, VPC peering, S3 lifecycle management, CloudFront distribution, CloudWatch alarms, Parameter Store, Secrets Manager, Route 53 DNS routing, and Lambda logging to CloudWatch.

## Services Used

- Amazon VPC
- Amazon EC2
- Internet Gateway
- NAT Gateway
- Security Groups
- Route Tables
- Bastion Host
- Application Load Balancer
- Auto Scaling Group
- Amazon S3
- Amazon CloudFront
- Amazon CloudWatch
- AWS Systems Manager Parameter Store
- AWS Secrets Manager
- Amazon Route 53
- AWS Lambda
- Amazon SNS
- VPC Peering

## Tasks Completed

### Lab 1: AWS Infrastructure and Services Lab
- Created a custom VPC with 2 public and 2 private subnets
- Deployed an Apache web server in a public EC2 instance
- Launched a private EC2 instance and accessed it through a bastion host
- Configured NAT Gateway for private subnet outbound internet access
- Deployed an application in a private instance and exposed it using an Application Load Balancer
- Created an Auto Scaling Group with 2 instances and tested scale-out behavior up to 4 instances using CPU stress
- Validated ASG self-healing by terminating an instance and verifying automatic replacement
- Created a second VPC and enabled VPC peering
- Deployed EC2 instances in both VPCs and tested connectivity
- Created an S3 lifecycle policy to transition objects between storage classes
- Created a CloudFront distribution to serve content from S3
- Configured Route 53 hosted zone and mapped a custom domain to the ALB
- Created a CloudWatch CPU alarm and forced it into `In alarm` state
- Stored and retrieved values using Parameter Store and Secrets Manager
- Launched EC2 instances in different AWS regions and tested Route 53 routing policies including simple, weighted, and latency routing

### Lab 2: CloudWatch Logs Using Lambda
- Created a Lambda function using Python
- Added custom logging statements using the Python logging module
- Configured the Lambda execution role with CloudWatch logging permissions
- Invoked the Lambda function with a test event
- Verified log group, log stream, and log events in CloudWatch Logs
- Confirmed end-to-end logging flow from Lambda to CloudWatch Logs

## Architecture Highlights

The main lab environment included:
- a custom VPC spanning two Availability Zones
- public subnets for internet-facing resources
- private subnets for internal application resources
- bastion host access for administrative control
- NAT Gateway for private outbound connectivity
- ALB for application traffic distribution
- Auto Scaling Group for elasticity and self-healing
- Route 53 for DNS routing
- CloudFront for CDN delivery
- CloudWatch for monitoring and logs
- secure secret and parameter storage using AWS-native services

## Key Validations Performed

- Public web application access through EC2 public IP
- Private server access through bastion host
- Private application access through ALB
- Auto Scaling scale-out under CPU load
- Auto Scaling replacement of terminated instance
- VPC peering communication between two VPCs
- S3 lifecycle policy configuration
- CloudFront access to S3-hosted content
- CloudWatch alarm state transition to `In alarm`
- Secure parameter and secret retrieval through AWS CLI
- Route 53 weighted and latency-based routing to different regions
- Lambda execution logs visible in CloudWatch Logs

## Troubleshooting and Learnings

Some real issues were encountered and resolved during implementation:

- Apache installation initially failed on the private instance because the subnet had no outbound internet path
- one private subnet route table was missing the NAT route, which affected ASG instance package access
- bastion SSH access failed temporarily after a Wi-Fi restart changed the public IP address
- Auto Scaling did not scale out at first because the dynamic scaling policy was missing
- weighted Route 53 testing was affected by DNS resolver caching, which required testing with different resolvers

These issues improved practical understanding of:
- route tables and subnet associations
- NAT Gateway dependency for private instances
- security group IP-based access control
- ASG target tracking behavior
- Route 53 DNS resolver behavior and caching

## Repository Structure

```text
aws-infrastructure-services-lab/
│
├── README.md
├── docs/
│   ├── aws_lab_documentation.docx
│   └── lab2_lambda_cloudwatch_logs_documentation.docx
│
├── architecture/
│   └── architecture-diagram.png
│
├── screenshots/
│   ├── vpc/
│   ├── ec2/
│   ├── alb-asg/
│   ├── vpc-peering/
│   ├── s3-cloudfront/
│   ├── cloudwatch/
│   ├── parameter-store-secrets/
│   ├── route53/
│   └── lambda-cloudwatch-logs/
│
└── notes/
    └── useful-commands.md


Documentation

Full step-by-step project documentation is included in the docs/ folder:

aws_lab_documentation.docx
lab2_lambda_cloudwatch_logs_documentation.docx

Useful commands used during implementation can be found in:

notes/useful-commands.md
Conclusion

This project provided hands-on experience with core AWS services across networking, compute, scaling, storage, security, DNS, monitoring, and serverless logging. It demonstrates practical implementation, validation, and troubleshooting of a production-style AWS lab environment.

Author

Hrishikesh

Notes

This project was built as a hands-on learning and implementation lab to strengthen practical AWS and cloud infrastructure skills.