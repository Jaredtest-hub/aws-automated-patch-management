# AWS Automated Patch Management Architecture

## Overview

The architecture uses Amazon EC2 and AWS Systems Manager Patch Manager to manage operating system patch compliance.

## Architecture Diagram

```mermaid
flowchart TD
    A["AWS Account<br/>ap-southeast-2"] --> B["Default VPC<br/>172.31.0.0/16"]
    B --> C["Public Subnet"]
    C --> D["Internet Gateway"]
    C --> E["EC2 Instance<br/>Amazon Linux 2023<br/>t3.micro"]
    E --> F["IAM Instance Profile"]
    F --> G["IAM Role<br/>AWS-Automated-Patch-Management-Role"]
    G --> H["AmazonSSMManagedInstanceCore"]
    E --> I["SSM Agent"]
    I --> J["AWS Systems Manager"]
    J --> K["Patch Manager"]
    K --> L["Initial Patch Scan"]
    K --> M["Patch Installation"]
    K --> N["Final Compliance Verification"]
```

## AWS Components

| Component | Configuration |
|---|---|
| AWS Region | ap-southeast-2 |
| VPC | Default VPC |
| VPC CIDR | 172.31.0.0/16 |
| EC2 Instance | t3.micro |
| Operating System | Amazon Linux 2023 |
| Security Group | aws-patch-management-sg |
| IAM Role | AWS-Automated-Patch-Management-Role |
| Instance Profile | AWS-Automated-Patch-Management-Profile |
| IAM Policy | AmazonSSMManagedInstanceCore |

## Network Configuration

The EC2 instance was deployed in the existing default VPC.

- Internet Gateway provides the VPC's internet route.
- The instance was assigned a public IPv4 address.
- Security group inbound rules were empty.
- Outbound traffic was allowed.
- No NAT Gateway was deployed.

## IAM Configuration

An EC2 IAM role was created with an EC2 trust relationship.

The role was added to an instance profile and attached to the EC2 instance.

The AWS-managed AmazonSSMManagedInstanceCore policy provides the permissions required for Systems Manager managed-node functionality.

## Operational Workflow

1. Launch the Amazon Linux 2023 EC2 instance.
2. Attach the IAM instance profile.
3. Confirm SSM Agent registration.
4. Execute the initial patch compliance scan.
5. Execute the patch installation operation.
6. Perform the final compliance scan.
7. Review patch compliance results.
8. Terminate the instance and remove project-created IAM and networking resources.

## Security Design

The deployment does not require inbound SSH access. Systems Manager provides remote management through the SSM Agent and outbound connectivity to AWS service endpoints.

## Cost Considerations

The project uses a small EC2 instance and avoids NAT Gateway deployment to minimise infrastructure costs.

Temporary AWS resources will be removed after project validation and GitHub publication.
