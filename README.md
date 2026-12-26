# Enterprise Infrastructure Home Lab

## Project Overview

An ongoing enterprise-style infrastructure project designed to
build, secure, automate, monitor, and maintain a mixed Windows
and Linux environment across multiple physical hosts.

This project emphasizes practical systems administration,
infrastructure engineering, operational reliability, security,
automation, and disaster recovery.

## Project Objectives

- Build a mixed Windows and Linux infrastructure.
- Implement virtualization across multiple physical hosts.
- Deploy redundant Active Directory domain controllers.
- Implement network segmentation and access controls.
- Integrate Linux systems with Active Directory.
- Automate configuration management using Ansible.
- Provision infrastructure using Terraform.
- Implement centralized monitoring and alerting.
- Develop and validate backup and recovery procedures.
- Perform controlled infrastructure failure simulations.

## Technology Stack

| Category | Technologies |
|---|---|
| Virtualization | Proxmox VE, KVM, QEMU, Libvirt |
| Linux | Ubuntu Server, Rocky Linux |
| Windows | Windows Server 2022, Active Directory |
| Networking | UniFi, VLANs, DNS, Linux Bridges |
| Containers | Docker, Portainer |
| Automation | Ansible, Bash, PowerShell |
| Infrastructure as Code | Terraform |
| Monitoring | CheckMK |
| Management | Cockpit, SSH, Git |

The technology stack includes both existing infrastructure
and technologies planned for later project phases.

## Infrastructure Architecture

The environment consists of two physical virtualization hosts
and a dedicated administration workstation.

### Host 1 - Ubuntu Server

- Intel Core i5-10400
- 32 GB RAM
- KVM/QEMU virtualization
- Libvirt management
- Cockpit management interface
- Dedicated NVMe virtual machine storage
- Existing Docker workloads

### Host 2 - Proxmox VE

- 32 GB RAM
- Existing virtualized workloads
- Planned Windows and Linux virtual machines
- Separate physical failure domain

### Administration Workstation

- Ubuntu Desktop
- AMD Ryzen 7 9800X3D
- 64 GB RAM
- SSH and infrastructure management
- Git version control
- Automation development

## Project Roadmap

| Phase | Description | Status |
|---|---|---|
| 01 | Ubuntu KVM Host Preparation | Configuration Complete |
| 02 | Bridged Networking | In Progress |
| 03 | Rocky Linux Deployment | Planned |
| 04 | Windows Active Directory Infrastructure | Planned |
| 05 | Network Segmentation | Planned |
| 06 | Linux Active Directory Integration | Planned |
| 07 | Ansible Configuration Management | Planned |
| 08 | Terraform Infrastructure Provisioning | Planned |
| 09 | Monitoring and Alerting | Planned |
| 10 | Backup and Disaster Recovery | Planned |
| 11 | Infrastructure Failure Simulations | Planned |

## Current Progress

### Phase 1 - Ubuntu KVM Host Preparation

- [x] Validate hardware virtualization support
- [x] Install KVM and QEMU
- [x] Configure Libvirt
- [x] Configure Cockpit
- [x] Configure administrative permissions
- [x] Configure dedicated VM storage
- [x] Configure filesystem access controls
- [x] Configure storage mount dependencies
- [x] Validate existing Docker container status
- [ ] Validate actual virtual machine startup
- [ ] Validate reboot persistence

### Phase 2 - Bridged Networking

- [x] Audit existing network configuration
- [x] Establish network health baseline
- [x] Create network configuration backups
- [x] Validate isolated Netplan generation
- [x] Test scheduled recovery timer execution
- [x] Test isolated bridge creation and removal
- [ ] Complete recovery script validation
- [ ] Perform controlled rollback testing
- [ ] Implement production LAN bridge
- [ ] Validate existing application connectivity
- [ ] Validate virtual machine connectivity
- [ ] Validate reboot persistence

## Operational Principles

- Minimize disruption to existing services.
- Establish baselines before infrastructure changes.
- Prepare rollback procedures before implementation.
- Validate configurations before deployment.
- Verify service functionality after changes.
- Apply least-privilege access controls.
- Maintain reproducible infrastructure configurations.
- Document failures, troubleshooting, and lessons learned.
- Distinguish verified results from planned implementations.

## Repository Structure

| Directory | Purpose |
|---|---|
| docs/ | Implementation and troubleshooting documentation |
| diagrams/ | Infrastructure and network architecture |
| ansible/ | Configuration management |
| terraform/ | Infrastructure as code |
| scripts/ | Administration and recovery scripts |
| configs/ | Sanitized configuration examples |
| screenshots/ | Sanitized implementation evidence |

## Security and Privacy

All published configurations and documentation are sanitized
to protect credentials, internal network information, and
sensitive infrastructure details.

## Project Status

Active development.

This repository documents a personal home lab environment.
It is continuously updated as infrastructure components are
implemented, tested, and validated.
