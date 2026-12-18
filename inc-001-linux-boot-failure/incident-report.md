# INC-001: Technical Incident Report

## 1. Incident Information

| Field | Details |
|---|---|
| Incident ID | INC-001 |
| Incident Date | December 17–18, 2026 |
| Incident Type | Operating System Boot Failure |
| Priority | High within the lab environment |
| Status | Service Restored |
| Resolution | Temporary Workaround |
| Root Cause | Unconfirmed |

## 2. Technical Environment

| Component | Specification |
|---|---|
| Host OS | Windows |
| Hypervisor | Oracle VirtualBox |
| Guest OS | Ubuntu 24.04 LTS |
| Host RAM | 16 GB |
| Guest RAM | Initially 2 GB |
| Virtual Disk | 25 GB |
| Graphics Controller | VMSVGA |
| Bootloader | GNU GRUB 2.12 |
| Affected Kernel | 7.0.0-44-generic |
| Working Kernel | 7.0.0-38-generic |

## 3. Incident Description

The Ubuntu virtual machine repeatedly froze at the boot
splash screen. The system failed to reach the login screen,
preventing access to the Linux administration environment.

Restarting the virtual machine did not resolve the issue.

## 4. Operational Impact

- Loss of access to the Linux virtual machine.
- Interruption of scheduled administration exercises.
- Inability to perform normal Linux operations.

The incident was limited to a personal lab environment.

## 5. Investigation and Troubleshooting

### 5.1 Host Resource Analysis

Windows Task Manager was used to investigate potential
resource bottlenecks.

Observed resource utilization:

- CPU: Approximately 5–6%
- Memory: Approximately 67–68%
- Disk: Approximately 1%
- Available host memory: 5 GB

No obvious host resource saturation was identified.

### 5.2 Virtual Machine State

The saved virtual machine state was discarded to eliminate
the possibility of repeatedly resuming a frozen session.

Result: The boot failure persisted.

### 5.3 Memory Allocation

Guest RAM was increased from 2048 MB to 4096 MB.

Result: No improvement.

### 5.4 Graphics Configuration

Video memory was increased from 16 MB to 128 MB.

The VMSVGA graphics controller was retained, with
3D acceleration disabled.

Result: No improvement.

### 5.5 Kernel Isolation

The GNU GRUB bootloader was accessed during startup.

Two installed kernel versions were identified:

- 7.0.0-44-generic
- 7.0.0-38-generic

The older kernel was selected manually through
Advanced options for Ubuntu.

Result: Ubuntu successfully booted.

This indicated a kernel-specific boot problem, although
the exact underlying cause remained unconfirmed.

### 5.6 Package Repository Investigation

An attempt to refresh the APT package index revealed
an invalid installation media repository.

Error:

    The repository 'file:/cdrom noble Release'
    no longer has a Release file.

The repository entry was located in:

    /etc/apt/sources.list

A backup of the configuration file was created before
commenting out the invalid repository entry.

APT package index refresh was subsequently successful.

### 5.7 Pre-Upgrade Validation

Available disk space and installed kernel packages
were inspected.

Approximately 15 GB of virtual disk space was available.

The working kernel image and core modules were marked
as manually installed to reduce the risk of automatic
package removal.

An APT upgrade simulation reported:

| Operation | Package Count |
|---|---:|
| Upgrades | 296 |
| New installations | 20 |
| Removals | 0 |
| Not upgraded | 0 |

A VirtualBox snapshot named Before-System-Upgrade
was created as a recovery point.

### 5.8 System Package Upgrade

Available package upgrades were installed.

The upgrade process regenerated initramfs files
for the installed kernels.

A subsequent normal boot attempt still resulted
in the system freezing.

Result: Package upgrades did not resolve the incident.

## 6. Workaround Implementation

The working older kernel was configured as the
default GRUB boot entry.

The original configuration file was backed up:

    sudo cp /etc/default/grub /etc/default/grub.bak

The configuration was edited using:

    sudo nano /etc/default/grub

The default boot entry was changed to:

    GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux 7.0.0-38-generic"

The updated configuration was applied using:

    sudo update-grub

Both kernel versions were retained.

## 7. Recovery Validation

The virtual machine was restarted without manually
selecting a kernel.

Ubuntu successfully booted using the configured
default entry.

Normal access to the Linux environment was restored.

## 8. Root Cause Assessment

The comparative boot tests indicate that the failure
is associated with kernel 7.0.0-44-generic or its
associated drivers or boot configuration.

A specific kernel defect or driver incompatibility
has not been established.

The APT repository error was a separate issue
discovered and corrected during troubleshooting.

## 9. Follow-Up Actions

- Retain the working kernel and recovery snapshot.
- Avoid unnecessary automatic package removal.
- Investigate failed boot logs when available.
- Continue reviewing security and kernel updates.
- Test future kernel versions before restoring
  normal default boot selection.
- Maintain backups of important lab files.

## 10. Lessons Learned

- Systematic troubleshooting and fault isolation.
- Host and guest resource monitoring.
- Linux kernel and bootloader management.
- APT repository configuration.
- Package upgrade simulation.
- Configuration backup and recovery.
- Virtual machine snapshot management.
- Change management and recovery validation.
- Distinguishing a workaround from a permanent fix.

## 11. Final Status

Service successfully restored through a temporary
workaround.

Permanent root cause resolution remains pending.

---

This report documents an actual technical incident
encountered in a personal Linux lab. Troubleshooting
was performed with AI-assisted guidance as part of
practical system administration training.
