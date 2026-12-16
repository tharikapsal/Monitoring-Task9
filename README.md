Task 9 – AWS SSM Agent Troubleshooting and Recovery

Project Overview

This project demonstrates troubleshooting and recovering an AWS EC2 instance that became disconnected from AWS Systems Manager (SSM).

AWS Services Used

- Amazon EC2
- AWS Systems Manager (SSM)
- Amazon EBS
- AWS IAM
- Amazon VPC

Troubleshooting and Recovery Steps

1. Identified the SSM Agent connection failure.
2. Checked EC2 instance status and network configuration.
3. Verified the IAM role and SSM permissions.
4. Launched a temporary recovery EC2 instance.
5. Detached the original EBS root volume.
6. Attached the volume to the recovery instance for log inspection.
7. Investigated SSM Agent logs and identified IMDS credential retrieval failures.
8. Safely unmounted and detached the original volume.
9. Reattached the original root volume to the original EC2 instance.
10. Started the original instance and verified SSM connectivity.

Final Verification

- EC2 instance: Running
- EC2 status checks: 3/3 passed
- SSM Managed Node: Online
- Session Manager: Successfully connected

Conclusion

Successfully recovered the original EC2 instance's AWS Systems Manager connectivity and verified access through Session Manager.

Screenshots

Screenshots demonstrating the recovery and final verification are included with this project submission.
