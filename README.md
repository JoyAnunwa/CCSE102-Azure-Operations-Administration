# CCSE-102: Azure Operations and Administration

## Project Overview

This repository contains the practical work completed for the ICDFA CCSE-102 Integrated Linux-Based Azure Operations and Administration assessment.

The project demonstrates cloud administration and security concepts through the ICDFA offline simulator, supported by practical Linux command-line operations.

## Laboratory Environment

- Operating system: Ubuntu 24.04.5 LTS
- Platform: Windows Subsystem for Linux (WSL 2)
- Python: 3.12.3
- Deployment approach: Single-machine mode (Mode A)

## Assessment Coverage

### E01: Resource Governance, RBAC and Policy
- Resource group creation and tagging
- Role assignment and access testing
- Resource locking
- Policy evaluation and audit logs

### E02: Compute, Network Security and Linux Operations
- Simulated virtual machine lifecycle management
- Network Security Group configuration
- SSH access rule testing
- Security policy evaluation
- Local Linux health-check service

### E03: Storage, Integrity and Backup/Recovery
- Storage security configuration
- Identification and remediation of insecure settings
- File upload and SHA-256 integrity verification
- Inventory backup and restoration

### E04: Monitoring, Audit and Assurance
- CPU monitoring threshold configuration
- Monitoring samples and alert review
- Audit log analysis
- Risk register preparation
- JSON report generation and checksum verification

## Repository Structure

- `azlocal.py`: Offline laboratory simulator
- `guides/`: Practical laboratory guides
- `scripts/`: Supporting Linux scripts
- `samples/`: Sample operational data
- `templates/`: Assessment templates
- `evidence/`: Screenshots, completed evidence log, risk register and JSON report
- `START_HERE.md`: Laboratory setup and usage instructions
- `SYSTEM_REQUIREMENTS.txt`: System requirements

## Reproducibility

Review `START_HERE.md` and the files in `guides/` for setup instructions and laboratory procedures.

Initialise the simulator locally using:

    python3 azlocal.py init

## Important Scope and Limitations

All cloud-related resource administration, RBAC, network security, storage, backup and monitoring activities in this assessment were performed using the local offline simulator.

No real Microsoft Azure tenant or cloud resources were used. The local Linux health-check service and designated command-line operations were performed in the actual Ubuntu environment.

Simulator-generated metrics and administrative results should not be interpreted as measurements or configurations from a live Azure environment.

## Academic Integrity and AI Assistance

ChatGPT was used for step-by-step guidance, troubleshooting, interpretation of command outputs and assistance with organising and documenting the practical work. The laboratory commands were executed by the student, who reviewed the results and prepared the assessment evidence.
