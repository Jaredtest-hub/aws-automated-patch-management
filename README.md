# AWS Automated Patch Management

An AWS infrastructure project demonstrating operating system patch management using Amazon EC2 and AWS Systems Manager Patch Manager.

## Project Overview

This project deploys an Amazon Linux 2023 EC2 instance and uses AWS Systems Manager to perform patch compliance scanning, patch installation and post-installation verification.

The objective is to demonstrate secure instance management and an operational patch management workflow without requiring inbound SSH access.

## Architecture

- **Cloud Provider:** Amazon Web Services (AWS)
- **Region:** ap-southeast-2
- **Compute:** Amazon EC2
- **Instance Type:** t3.micro
- **Operating System:** Amazon Linux 2023
- **Management Service:** AWS Systems Manager
- **Patching Service:** Systems Manager Patch Manager
- **IAM:** EC2 instance role with AmazonSSMManagedInstanceCore
- **Networking:** Default VPC with Internet Gateway
- **Security:** No inbound security group rules

See [Architecture Documentation](docs/architecture.md).

## Project Objectives

1. Configure IAM permissions for EC2 Systems Manager access.
2. Deploy an Amazon Linux 2023 EC2 instance.
3. Register the instance as an SSM managed node.
4. Perform an initial patch compliance scan.
5. Execute a patch installation operation.
6. Perform a final compliance scan.
7. Verify and document patch management results.
8. Clean up all project-created AWS resources.

## Implementation Workflow

| Stage | Description |
|---|---|
| Section 01 | Project setup and architecture |
| Section 02 | IAM configuration and EC2 deployment |
| Section 03 | SSM registration and validation |
| Section 04 | Patch scanning and installation |
| Section 05 | Final verification and AWS cleanup |

## Patch Management Results

### Initial Scan

| Metric | Result |
|---|---:|
| Missing patches | 0 |
| Failed patches | 0 |
| Installed patches | 75 |
| Installed other patches | 420 |

### Patch Installation

| Metric | Result |
|---|---|
| Operation | Install |
| Execution status | Success |
| Response code | 0 |
| Reboot option | NoReboot |

### Final Compliance Scan

| Metric | Result |
|---|---:|
| Scan status | Success |
| Missing patches | 0 |
| Failed patches | 0 |
| Installed patches | 75 |
| Installed other patches | 420 |
| Pending reboot | 0 |

**Findings:** The initial scan identified no missing patches. The installation operation completed successfully, but no new patches were required. The final scan confirmed zero missing patches, zero failures and zero pending reboots.

## Repository Structure

```text
aws-automated-patch-management/
|-- README.md
|-- .gitignore
|-- docs/
|   `-- architecture.md
|-- evidence/
|   |-- 01-ec2-deployment.json
|   |-- 02-security-group.json
|   |-- 03-ssm-registration.json
|   |-- 04-patch-installation.json
|   `-- 05-final-patch-compliance.json
|-- reports/
|   |-- section-01/
|   |-- section-02/
|   |-- section-03/
|   |-- section-04/
|   `-- section-05/
|       `-- aws-cleanup-report.md
`-- scripts/
    `-- ec2-trust-policy.json
```

## Security Considerations

- No inbound SSH access was configured.
- EC2 accessed Systems Manager using an IAM instance profile.
- AmazonSSMManagedInstanceCore was attached to the EC2 role.
- Outbound connectivity was permitted for Systems Manager communication.
- No NAT Gateway was deployed.

## Cost Management

This project uses a small EC2 instance and avoids NAT Gateway deployment.

EC2 compute, EBS storage and public IPv4 usage may incur charges while resources are active.

All temporary project resources were removed after implementation, evidence collection and GitHub publication.

## Project Status

- [x] Architecture design
- [x] IAM configuration
- [x] EC2 deployment
- [x] SSM registration
- [x] Patch scanning
- [x] Patch installation execution
- [x] Final compliance verification
- [x] GitHub publication
- [x] AWS resource cleanup
