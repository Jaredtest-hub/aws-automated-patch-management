# Section 01 - Project Setup and Architecture

## Objective
Establish the project structure and define the architecture for an AWS automated patch management lab.

## Project Configuration
- Project: AWS Automated Patch Management
- Cloud Provider: Amazon Web Services
- Region: ap-southeast-2
- Compute Platform: Amazon EC2
- Operating System: Amazon Linux 2023
- Management Service: AWS Systems Manager Patch Manager

## Architecture Decisions
- Use a temporary t3.micro EC2 instance.
- Use the existing default VPC.
- Use an IAM instance profile for Systems Manager access.
- Avoid inbound SSH access.
- Use the existing Internet Gateway for outbound connectivity.
- Avoid NAT Gateway deployment to minimise costs.

## Project Structure
- docs: Architecture documentation.
- reports: Implementation and validation reports.
- scripts: Supporting configuration files.

## Result
SUCCESS - Project structure and architecture documentation established.
