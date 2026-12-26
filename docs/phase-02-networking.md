# Phase 02 - Bridged Networking

## Status

In Progress - Recovery Preparation

The live network bridge has not yet been implemented.
The host remains operational on its original network
configuration.

## Objective

Implement bridged networking on the Ubuntu KVM host
to provide virtual machines with direct LAN connectivity
while preserving existing host and application availability.

## Implementation Requirements

- Preserve the existing host IP address.
- Maintain existing gateway and DNS connectivity.
- Preserve existing Docker networks.
- Preserve the default Libvirt NAT network.
- Minimize disruption to existing applications.
- Establish and validate recovery procedures.
- Maintain physical console access during network changes.
- Verify application functionality following implementation.

## 1. Network Architecture

### Existing Architecture

    LAN / Gateway
        |
    Physical NIC
        |
    Ubuntu Server
        |
        +-- Docker Networks
        |   +-- Existing Applications
        |
        +-- Libvirt NAT Network

### Target Architecture

    LAN / Gateway
        |
    Physical NIC
        |
    Linux Bridge (br0)
        |
        +-- Ubuntu Host
        |
        +-- LAN-connected Virtual Machines

    Ubuntu Host
        |
        +-- Existing Docker Networks
        |
        +-- Libvirt NAT Network

The existing Docker and Libvirt NAT networks will remain
in place alongside the new LAN bridge.

The host IP configuration will move from the physical
network interface to the Linux bridge.

## 2. Risk Assessment

The Ubuntu host provides existing application services.
Network configuration changes could interrupt access
to those services.

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Incorrect network configuration | Loss of connectivity | Configuration validation |
| Failed bridge activation | Host unreachable | Physical console access |
| Incorrect IP assignment | Address conflict | Preserve existing reservation |
| Routing failure | Loss of network access | Verify default route |
| DNS failure | Application resolution issues | Validate DNS configuration |
| Docker network disruption | Application outage | Preserve existing networks |
| Recovery script failure | Extended outage | Independent recovery planning |
| Overlapping recovery operations | Configuration inconsistency | Prevent concurrent recovery |

## 3. Network Configuration Audit

Reviewed the existing host network configuration before
making changes.

Audit commands included:

    ip -br addr
    ip -4 route
    nmcli device status
    nmcli connection show
    resolvectl status
    sudo netplan get
    docker network ls
    virsh -c qemu:///system net-list --all
    sudo iptables -S

### Findings

- NetworkManager is the active network renderer.
- Netplan manages the host network configuration.
- Multiple Netplan configuration files contribute to
  the effective network configuration.
- The physical interface provides host LAN connectivity.
- Docker maintains multiple independent bridge networks.
- Libvirt maintains a separate NAT network.
- Existing firewall rules must be considered during
  virtual machine connectivity testing.

### Design Decision

Retain NetworkManager rather than introduce an
unnecessary network renderer migration.

This reduces the scope of the infrastructure change
and limits additional operational risk.

## 4. Pre-Change Health Baseline

Established a baseline before modifying networking.

| Validation | Result |
|---|---|
| Host network connectivity | Operational |
| Gateway connectivity | Successful |
| Internet connectivity | Successful |
| DNS resolution | Successful |
| Docker containers | 21 of 21 running |
| Libvirt NAT network | Active |
| Failed systemd units | 0 |

Application-level validation will also be required
following the live network migration.

## 5. Configuration Backup

Created backups of the existing Netplan and
NetworkManager configuration directories.

Backup scope:

    /etc/netplan/
    /etc/NetworkManager/

The backups are stored locally in a restricted
administrative directory.

### Validation

- Backup directory existence verified.
- Expected Netplan configuration files present.
- NetworkManager configuration backup present.
- Isolated Netplan configuration generation successful.
- Final source-to-backup comparison remains pending.

Actual backup files are intentionally excluded from
this public repository.

## 6. Isolated Configuration Validation

Used an isolated configuration directory to validate
the existing Netplan configuration without modifying
the live network.

Example validation command:

    sudo netplan generate --root-dir /path/to/staging

### Results

- NetworkManager profile generation successful.
- Deprecated gateway configuration syntax identified.
- No fatal configuration generation errors observed.
- Live network configuration remained unchanged.

### Lessons Learned

Netplan can combine settings from multiple YAML files.

Reviewing individual files is not sufficient to
understand the complete effective configuration.

Deprecated configuration syntax should be addressed
during planned changes rather than through unrelated
modifications to a working environment.

## 7. Scheduled Recovery Testing

Investigated systemd transient timers as a mechanism
for scheduling automatic network recovery.

The initial test used a harmless logging script
instead of modifying the network.

### Test Objectives

- Verify scheduled script execution.
- Verify execution with administrative privileges.
- Verify service completion.
- Verify timer cancellation.
- Review execution logs.

Example timer syntax:

    sudo systemd-run \
      --unit=network-rollback-test \
      --on-active=60s \
      /path/to/test-script.sh

Example validation commands:

    sudo systemctl list-timers --all
    sudo journalctl -u network-rollback-test.service

### Results

- Scheduled script execution successful.
- Execution as root verified.
- Test service completed successfully.
- Timer cancellation verified at the time of inspection.
- Final post-deadline cancellation verification pending.

### Limitation

Successful execution of a harmless scheduled script
does not prove that an actual network recovery
operation will succeed.

The recovery script requires separate validation.

## 8. Isolated Bridge Testing

Created a temporary Linux bridge without attaching
the host's physical network interface.

### Test Objectives

- Validate bridge creation.
- Validate bridge removal.
- Preserve existing host connectivity.
- Preserve existing Docker networks.
- Preserve the Libvirt NAT network.

### Troubleshooting

An initial bridge creation attempt failed because
the interface name exceeded the Linux interface
name length limit.

Linux network interface names are limited to
15 characters.

Resolved the issue by selecting a shorter name.

### Results

- Temporary bridge creation successful.
- Temporary bridge removal successful.
- Original physical interface remained operational.
- Gateway connectivity maintained.
- All 21 Docker containers remained running.
- Libvirt NAT network remained active.
- No failed systemd units observed.

### Limitation

The temporary bridge did not contain the physical
network interface.

This test does not validate migration of the host
IP address to a live LAN bridge.

## 9. Network Recovery Design

A primary rollback script has been prepared to
restore the original network configuration.

### Intended Recovery Workflow

1. Verify required backup files.
2. Preserve the failed network configuration.
3. Restore the original Netplan configuration.
4. Generate the restored network configuration.
5. Remove the migration-related bridge.
6. Apply the restored configuration.
7. Reactivate the original network connection.
8. Verify the expected host IP address.
9. Verify the default route.
10. Verify gateway connectivity.
11. Confirm bridge cleanup.

### Additional Recovery Planning

A separate emergency recovery mechanism has been
proposed for situations where the primary rollback
does not restore connectivity.

The emergency mechanism requires further review
before implementation.

### Current Limitations

- Actual saved rollback script requires verification.
- Primary rollback has not been runtime-tested.
- Emergency recovery implementation is unconfirmed.
- Recovery from an active physical bridge is untested.
- Restoring Netplan YAML does not necessarily restore
  every NetworkManager profile or runtime setting.
- Gateway connectivity does not prove full application
  availability.
- Concurrent recovery operations must be avoided.

Recovery scripts will not be published as validated
solutions until appropriate testing is completed.

## 10. Change Management Plan

The live bridge migration will follow a controlled
implementation process.

### Pre-Implementation

- Verify configuration backups.
- Review recovery scripts.
- Confirm physical console access.
- Confirm existing IP reservation.
- Validate scheduled recovery mechanisms.
- Prepare the target network configuration.
- Validate configuration generation in isolation.
- Establish a fresh infrastructure health baseline.

### Implementation

- Schedule an independently validated recovery timer.
- Apply the bridge configuration from the physical console.
- Verify physical interface bridge membership.
- Verify host IP address and default route.
- Verify gateway connectivity and DNS resolution.
- Establish a new remote management session.
- Cancel scheduled recovery only after successful
  validation and confirmation it has not started.

### Post-Implementation

- Verify Docker container status.
- Verify existing application connectivity.
- Verify Cockpit and SSH access.
- Verify Libvirt NAT network functionality.
- Test LAN connectivity from a bridged virtual machine.
- Validate configuration persistence after reboot.
- Record final configuration and test results.

## 11. Lessons Learned

- Infrastructure changes require a verified baseline.
- Configuration backups must be validated.
- Recovery procedures should be tested before they
  are needed.
- Scheduled execution and successful recovery are
  separate validation requirements.
- Isolated testing reduces unnecessary operational risk.
- Container uptime does not guarantee application
  availability.
- Physical console access is important when modifying
  remote network connectivity.
- Existing infrastructure should be preserved unless
  modification is required by the project.
- Configuration changes should have clearly defined
  acceptance criteria.

## 12. Acceptance Criteria

- [x] Existing network configuration audited
- [x] Network health baseline established
- [x] Configuration backups created
- [x] Isolated Netplan generation validated
- [x] Scheduled recovery timer execution tested
- [x] Isolated bridge creation tested
- [x] Isolated bridge removal tested
- [x] Existing container status verified
- [ ] Final backup comparison completed
- [ ] Post-deadline timer cancellation verified
- [ ] Actual rollback script reviewed
- [ ] Emergency recovery procedure reviewed
- [ ] Controlled rollback testing completed
- [ ] Target bridge configuration prepared
- [ ] Target configuration validated
- [ ] Live LAN bridge implemented
- [ ] Host connectivity validated
- [ ] Existing application connectivity validated
- [ ] Bridged virtual machine connectivity validated
- [ ] Libvirt NAT functionality validated
- [ ] Reboot persistence validated

## Current Checkpoint

Recovery preparation and controlled rollback testing.

The original host network configuration remains active.

No live bridge migration has been performed.

## Next Phase

Phase 03 - Rocky Linux Deployment

Begin deployment of Rocky Linux virtual machines
after completing the required networking validation.
