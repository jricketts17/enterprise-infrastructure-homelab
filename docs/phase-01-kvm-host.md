# Phase 01 - Ubuntu KVM Host Preparation

## Status

Configuration Complete - Functional Validation Pending

## Objective

Extend an existing Ubuntu Docker server to support KVM-based
virtualization without migrating or unnecessarily disrupting
existing containerized workloads.

The host will provide additional virtualization capacity and
serve as a separate physical failure domain from the existing
Proxmox environment.

## Hardware and Environment

| Component | Specification |
|---|---|
| Processor | Intel Core i5-10400 |
| CPU Resources | 6 cores / 12 threads |
| Memory | 32 GB |
| Operating System | Ubuntu 26.04.1 LTS |
| VM Storage | Dedicated NVMe SSD |
| Hypervisor | KVM/QEMU |
| Management | Libvirt and Cockpit |
| Existing Workloads | Docker containers |

## Implementation Requirements

- Preserve existing Docker workloads.
- Verify hardware virtualization support.
- Implement local virtualization management.
- Avoid unnecessary privileged access.
- Configure dedicated virtual machine storage.
- Establish persistent storage configuration.
- Validate infrastructure health before and after changes.

## 1. Hardware Virtualization Validation

Verified hardware virtualization support, KVM device
availability, and IOMMU support.

Validation commands:

    lscpu
    ls -l /dev/kvm
    sudo kvm-ok
    sudo virt-host-validate qemu

### Results

- Intel VT-x support available.
- KVM device available.
- IOMMU enabled.
- Hardware virtualization validation successful.
- Confidential guest support unavailable but not required
  for the intended workloads.

## 2. KVM and Libvirt Installation

Installed the required virtualization packages:

    sudo apt install qemu-system-x86 \
      libvirt-daemon-system \
      libvirt-clients \
      virtinst \
      cpu-checker

### Troubleshooting

The qemu-kvm package was provided as a virtual package
in the installed Ubuntu release.

Resolved the package selection issue by explicitly
installing the qemu-system-x86 provider.

### Service Validation

    systemctl is-active libvirtd.service
    systemctl is-enabled libvirtd.service
    virsh -c qemu:///system list --all

### Results

- Libvirt service active and enabled.
- Local management sockets operational.
- Remote TCP and TLS sockets disabled.
- Local virtualization management verified.

## 3. Administrative Access

Configured the administrative account for virtualization
management without requiring elevated privileges for
routine Libvirt operations.

    sudo usermod -aG libvirt,kvm "$USER"

A new login session was required before the updated
group memberships became effective.

Validation:

    id
    virsh -c qemu:///system list --all

### Results

- Required group memberships verified.
- Libvirt management access without sudo verified.
- Local socket ownership and permissions reviewed.

## 4. Cockpit Management Interface

Installed Cockpit and its virtual machine management
extension.

    sudo apt install cockpit cockpit-machines
    sudo systemctl enable --now cockpit.socket

Validation:

    systemctl is-active cockpit.socket
    systemctl is-enabled cockpit.socket

### Results

- Cockpit socket active and enabled.
- Web management interface accessible.
- Virtual machine management interface verified.

## 5. Dedicated Virtual Machine Storage

Configured an existing NVMe filesystem for virtual
machine images and installation media.

Logical storage layout:

    VM_STORAGE/
    └── virtualization/
        ├── images/
        └── iso/

Configured separate Libvirt directory storage pools:

| Pool | Purpose |
|---|---|
| nvme-vms | Virtual machine disk images |
| nvme-iso | Operating system installation media |

Both storage pools were configured for automatic startup.

Validation:

    virsh -c qemu:///system pool-list --all

### Results

- Dedicated NVMe storage available.
- Both storage pools active.
- Storage pool autostart configured.
- Approximately 619 GiB of filesystem capacity available
  at the implementation checkpoint.

## 6. Storage Permissions and Access Controls

### Problem

The QEMU service account required access to storage
located beneath a restricted filesystem mount point.

Broad filesystem permission changes would have granted
unnecessary access to unrelated files.

### Resolution

Implemented POSIX Access Control Lists (ACLs) to provide
targeted permissions to the libvirt-qemu service account.

Permission design:

| Location | Access |
|---|---|
| Storage mount root | Traverse only |
| Virtualization directory | Read and traverse |
| VM images directory | Read, write and traverse |
| ISO directory | Read and traverse |

### Validation

Performed functional directory traversal and temporary
file creation and removal tests under the QEMU service
account.

### Results

- Directory traversal successful.
- Temporary file creation successful.
- Temporary file removal successful.
- Broad filesystem permission changes avoided.

### Outstanding Issue

Some permission diagnostic commands returned unexpected
results despite successful functional access tests.

The underlying discrepancy remains unconfirmed.

Actual virtual machine startup under QEMU confinement
will provide additional validation.

## 7. Storage Mount Dependencies

Configured a systemd service override to establish
a dependency between Libvirt and the dedicated
storage filesystem.

Example configuration:

    [Unit]
    RequiresMountsFor=/mnt/vm-storage

The path above is a sanitized example.

### Purpose

Reduce the risk of Libvirt starting before the required
virtual machine storage filesystem is mounted.

### Results

- Mount dependency configured.
- Systemd configuration reloaded.
- Storage pool autostart configured.
- Reboot persistence testing remains pending.

## 8. Default Virtualization Network

Reviewed the default Libvirt NAT network.

Validation:

    virsh -c qemu:///system net-list --all

### Results

- Default NAT network active.
- Persistent network configuration verified.
- Network autostart enabled.
- Existing Docker networks retained.

A dedicated LAN bridge will be implemented in Phase 02
for virtual machines requiring direct LAN connectivity.

## 9. Infrastructure Health Validation

Performed post-implementation health checks.

    free -h
    df -h
    docker ps
    systemctl --failed --no-pager
    sudo virt-host-validate qemu

### Results

| Validation | Result |
|---|---|
| Existing Docker containers | 21 of 21 running |
| Failed systemd units | 0 |
| Libvirt management | Operational |
| Cockpit management | Operational |
| Storage pools | Active |
| Available RAM | Approximately 23 GiB |
| Available VM storage | Approximately 619 GiB |

Container status confirms that the existing containers
remained running. Full application-level connectivity
validation is a separate requirement.

## 10. Lessons Learned

- Package availability and naming can differ between
  Linux distributions and releases.
- Group membership changes require a refreshed session.
- ACLs provide granular filesystem access without
  unnecessarily broad permissions.
- Storage mount dependencies improve startup reliability.
- Functional access tests are important when diagnostic
  commands return unexpected results.
- Existing workload health should be checked before
  and after infrastructure changes.
- Successful configuration does not replace functional
  validation.

## 11. Acceptance Criteria

- [x] Hardware virtualization support verified
- [x] KVM and QEMU installed
- [x] Libvirt operational
- [x] Administrative access configured
- [x] Cockpit operational
- [x] Dedicated VM storage configured
- [x] Storage ACLs configured
- [x] Functional storage access tested
- [x] Storage mount dependency configured
- [x] Default NAT network operational
- [x] Existing Docker container status verified
- [ ] Actual virtual machine startup validated
- [ ] Guest network connectivity validated
- [ ] Reboot persistence validated

## Next Phase

Phase 02 - Bridged Networking

Implement direct LAN connectivity for virtual machines
while preserving existing host connectivity and
containerized workloads.

Prepare and validate recovery procedures before
modifying the live network configuration.
