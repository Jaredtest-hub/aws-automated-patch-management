# Section 04 - Patch Scanning and Installation

## Objective

Use AWS Systems Manager Patch Manager to scan, install and verify operating system patches.

## Initial Patch Scan

- Operation: Scan
- Missing patches: 0
- Failed patches: 0
- Installed patches: 75
- Installed other patches: 420

## Patch Installation

- Operation: Install
- Command ID: REDACTED
- Execution Status: Success
- Response Code: 0
- Reboot Option: NoReboot

## Final Compliance Scan

- Operation: Scan
- Execution Status: Success
- Missing patches: 0
- Failed patches: 0
- Installed patches: 75
- Installed other patches: 420
- Installed pending reboot: 0

## Findings

The initial scan identified no missing patches.

The installation operation completed successfully, but no new patches were required.

The final scan confirmed that the instance remained compliant with zero missing patches, zero failures and zero pending reboots.

## Conclusion

AWS Systems Manager Patch Manager successfully performed patch scanning, installation execution and final compliance verification on the Amazon Linux 2023 instance.
