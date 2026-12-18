# INC-001: Linux Command Reference

## 1. System Diagnostics

| Command | Purpose |
|---|---|
| `uname -r` | Display the running kernel version |
| `df -h` | Check filesystem capacity and available disk space |
| `dpkg --list \| grep linux-image` | Identify installed kernel image packages |

## 2. APT Repository Troubleshooting

Locate the invalid CD-ROM repository entry:

```bash
grep -Rni cdrom /etc/apt/sources.list /etc/apt/sources.list.d/
```

Back up the repository configuration:

```bash
sudo cp /etc/apt/sources.list /etc/apt/sources.list.bak
```

Edit the configuration:

```bash
sudo nano /etc/apt/sources.list
```

Disable the invalid repository by adding a comment:

```text
#deb [check-date=no] file:///cdrom noble main restricted
```

Refresh the package index:

```bash
sudo apt update
```

Result: APT repository functionality restored.

## 3. Package Management

Identify available Linux-related package updates:

```bash
apt list --upgradable 2>/dev/null | grep '^linux-'
```

Protect the working kernel image and core modules from
automatic dependency removal:

```bash
sudo apt-mark manual linux-image-7.0.0-38-generic linux-modules-7.0.0-38-generic
```

Simulate package upgrades:

```bash
sudo apt upgrade --simulate
```

Filter the simulation summary:

```bash
sudo apt upgrade --simulate | grep -E 'upgraded|newly installed|to remove'
```

Install available package upgrades:

```bash
sudo apt upgrade
```

Result: Packages upgraded, but the original boot
failure persisted.

## 4. GRUB Configuration and Recovery

Back up the GRUB configuration:

```bash
sudo cp /etc/default/grub /etc/default/grub.bak
```

Edit the configuration:

```bash
sudo nano /etc/default/grub
```

Configure the working kernel as the default boot entry:

```bash
GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux 7.0.0-38-generic"
```

Regenerate the GRUB configuration:

```bash
sudo update-grub
```

Restart the operating system:

```bash
sudo reboot
```

Verify the running kernel:

```bash
uname -r
```

Result: Ubuntu successfully booted automatically
using the working older kernel.

## 5. Command Safety

- Back up configuration files before editing.
- Review commands before executing them with sudo.
- Simulate package upgrades before installation.
- Preserve functional recovery options.
- Validate system functionality after changes.
- Avoid removing working kernel packages.

## 6. Final Outcome

System availability was restored through a temporary
boot configuration workaround.

The underlying cause of the newer kernel's boot
failure remains unconfirmed.

These commands are documented for this specific lab
environment and should not be executed blindly on
other systems.
