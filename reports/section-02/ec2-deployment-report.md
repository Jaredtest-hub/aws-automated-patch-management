# Section 02 - IAM Configuration and EC2 Deployment

## Objective

Create the IAM resources and deploy an Amazon Linux 2023 EC2 instance.

## IAM Configuration

- IAM Role: AWS-Automated-Patch-Management-Role
- Instance Profile: AWS-Automated-Patch-Management-Profile
- Trust Principal: ec2.amazonaws.com
- Attached Policy: AmazonSSMManagedInstanceCore

## EC2 Configuration

- Instance ID: REDACTED
- Instance Type: t3.micro
- Operating System: Amazon Linux 2023
- VPC: Default VPC
- Subnet: Public Subnet
- Security Group: aws-patch-management-sg
- Public IP: REDACTED
- Private IP: REDACTED

## Security Configuration

- No inbound security group rules.
- Outbound traffic permitted.
- IAM instance profile attached to EC2.
- No SSH access required for Systems Manager management.

## Deployment Result

SUCCESS - EC2 instance launched and entered the running state with the intended IAM instance profile.
