# CCSE-102 - Individual Laboratory Evidence Log

Student name: Joy Ifeoma Anunwa
Registration number:
Linux distribution and version: Ubuntu 24.04.5 LTS on Windows Subsystem for Linux 2 (WSL 2)
Date: 2 December 2026

## Lab 1 - Governance and access

Commands executed:
Initialised and checked the simulator; created and listed resource group rg-icdfa-lab; assigned the Reader role to analyst; tested write access; attempted a restricted VM creation; applied and removed a resource lock; ran a policy check and reviewed audit logs.

Observed output:
Resource group created successfully with owner, environment, location and lock-status tags. The policy check returned zero findings.

RBAC denial test result:
The analyst account was denied write access at the resource-group scope. A VM creation attempt by analyst was also denied because the account did not have write permission.

Resource group policy findings:
No policy findings were reported during the final check.

Screenshots / output file references:
E01-Resource-Governance/

## Lab 2 - Compute, virtual network and real Linux service

Simulated VM lifecycle proof:
Created vm-demo with size B1s in rg-icdfa-lab, started it and confirmed its running state.

NSG rule and packet decision proof:
Created nsg-demo with default-deny behaviour. SSH traffic from 192.168.56.20 was allowed by the restricted rule, while traffic from 203.0.113.20 was denied. A temporary rule allowing SSH from 0.0.0.0/0 triggered an ssh-exposure policy finding. The risky rule was removed, and the subsequent policy check returned zero findings.

Real Linux service health-check output:
Started the local health service on 127.0.0.1:8088. A curl request to /health returned a healthy status, and the service responded with HTTP 200. The ss command confirmed that the service was listening on 127.0.0.1:8088.

SSH connection or local-only alternative:
No actual SSH connection to a cloud VM was established. The NSG SSH access decisions were tested in the simulator, while the real local-only HTTP health service was used to demonstrate Linux service operations.

Security observations:
SSH access should be restricted to approved source IP ranges. The policy scan successfully identified the temporary unrestricted SSH rule.

## Lab 3 - Storage, integrity and recovery

Uploaded file SHA-256:
c067bc4c4808c9543f5c295cd5b41364b2705f7e2c6039394230589a1cf934f3

Verification before restore:
Blob integrity verification passed. The actual SHA-256 hash matched the expected hash.

Backup label:
known-good

State change before restore:
The simulated VM vm-demo was stopped before the inventory backup was restored.

Restore outcome:
The restore operation completed and reported verified=true. A subsequent VM listing showed vm-demo running again.

Scope / recovery limitations:
The backup covered the simulator's JSON inventory only. It did not restore uploaded blob contents or real VM disk data. The uploaded operations-file remained present after the restore and retained its recorded SHA-256 hash.

## Lab 4 - Monitoring and incident operations

Alert threshold and evaluated alerts:
Configured a high-cpu alert threshold of 85%. Synthetic CPU samples of 86% and 94% generated two alerts for vm-demo.

Audit trail finding:
The audit trail recorded resource creation, role assignment, access checks, a denied authorisation attempt, network security changes, storage operations and backup activity.

Risk register and remediation:
Completed a risk register containing five entries covering storage security, network security, access management, backup and recovery, and monitoring. The identified configuration weaknesses were remediated where applicable. The backup coverage limitation and monitoring observations were documented with proposed controls.

Final integrity-checked report:
evidence/cloud_operations_report.json
SHA-256: 5a528c44fcecb69a21e7571d75cb9a4e13b43bd421904e90d8d22c9615487e60

## Academic integrity

I performed the laboratory activities using local resources and the ICDFA offline simulator. No real Microsoft Azure tenant or Azure resources were used.

What AI assistance (if any) I used:
I used ChatGPT for step-by-step technical guidance, troubleshooting, interpretation of command outputs and assistance with organising and drafting the documentation. I executed the laboratory commands, observed the results and reviewed the evidence recorded in this log.
