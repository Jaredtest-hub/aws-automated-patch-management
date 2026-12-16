# Section 05 - AWS Resource Cleanup and Verification

## 1. Objective

The objective of this section was to safely remove all AWS resources created for the AWS Automated Patch Management project after successful implementation, evidence collection, and GitHub publication.

## 2. Cleanup Scope

The following project resources were removed:

| Resource | Cleanup Action | Result |
|---|---|---|
| Amazon EC2 instance | Terminated | Successful |
| Associated EBS volume | Delete on termination | Deleted |
| Project security group | Deleted | Successful |
| IAM managed policy attachment | Detached | Successful |
| IAM instance profile | Deleted | Successful |
| IAM role | Deleted | Successful |
| Systems Manager registration | Verified | No active registration |

## 3. Verification Results

Final AWS CLI verification confirmed:

- EC2 instance state: terminated.
- EBS volume: InvalidVolume.NotFound.
- Security group: InvalidGroup.Not.Found.
- IAM role: NoSuchEntity.
- IAM instance profile: NoSuchEntity.
- Systems Manager managed instance information: empty results.

These results confirm that the project-created resources were successfully removed.

## 4. Shared Infrastructure Preservation

The following shared default networking resources were intentionally preserved:

- Default VPC.
- Default subnet.
- Existing route table.
- Internet Gateway.

No shared networking infrastructure was deleted.

## 5. Cost Management

The EC2 instance was terminated and its EBS volume was automatically deleted through the configured DeleteOnTermination setting.

The project security group and IAM resources were also removed.

This prevents continued compute and attached storage charges from the project's deployed resources.

## 6. Final Status

SUCCESS - AWS Automated Patch Management implementation, evidence collection, GitHub publication, and AWS resource cleanup completed.

All project-created AWS resources checked during the final audit were confirmed removed.
