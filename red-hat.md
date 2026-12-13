# COMPLETE RED HAT LINUX SYSTEM ADMINISTRATION
## Ubuntu-to-Red Hat Administration Reference
### From Basic Linux Administration to Advanced System Administration

**Distributions covered:**
- Red Hat Enterprise Linux (RHEL)
- Rocky Linux
- AlmaLinux
- Fedora

**Prerequisite:** Basic Linux knowledge and familiarity with Ubuntu administration.

---

# TABLE OF CONTENTS

## PART 1: RED HAT FUNDAMENTALS
1. Introduction to Red Hat Linux
2. Red Hat Distribution Family
3. Ubuntu vs Red Hat Architecture
4. Identifying the Distribution and Version
5. Important Red Hat Directories
6. Root User and Privilege Management

## PART 2: PACKAGE MANAGEMENT
7. Understanding RPM
8. Understanding DNF
9. DNF Commands and Options
10. RPM Commands and Options
11. Package Verification and Integrity
12. Repository Management
13. GPG Package Verification
14. Package Groups and Modules
15. Package History and Rollback
16. Software Installation Sources

## PART 3: USERS AND AUTHENTICATION
17. User Management
18. Group Management
19. Password Management
20. Sudo and Wheel Group
21. PAM Authentication
22. Authselect
23. SSH Authentication
24. Password Policies
25. User and Group Configuration Files

## PART 4: FILE SYSTEM AND STORAGE
26. Linux File System Hierarchy
27. File System Types
28. Partition Management
29. Mounting and Unmounting
30. Persistent Mounting with fstab
31. LVM
32. Swap Management
33. Disk Usage and Quotas
34. Filesystem Integrity and Repair
35. XFS Administration

## PART 5: PERMISSIONS AND ACCESS CONTROL
36. Linux Permissions
37. Ownership
38. chmod, chown and chgrp
39. umask
40. ACL
41. SUID, SGID and Sticky Bit
42. SELinux

## PART 6: NETWORK ADMINISTRATION
43. Network Interfaces
44. NetworkManager
45. nmcli
46. IP Address Configuration
47. DNS Configuration
48. Hostname Management
49. Routing
50. Network Troubleshooting

## PART 7: FIREWALL AND SECURITY
51. firewalld
52. firewall-cmd
53. Zones
54. Services and Ports
55. Rich Rules
56. NAT and Masquerading
57. SSH Security
58. SELinux Security Management
59. System-wide Cryptographic Policies
60. Automatic Security Updates

## PART 8: SYSTEMD AND SERVICES
61. Understanding systemd
62. Managing Services
63. Targets
64. Systemd Units
65. Systemd Sockets
66. Systemd Timers
67. Service Dependencies
68. Service Troubleshooting

## PART 9: LOGGING AND MONITORING
69. journald
70. journalctl
71. rsyslog
72. Log Locations
73. Log Rotation
74. System Monitoring
75. Process Management

## PART 10: BOOT AND SYSTEM RECOVERY
76. BIOS and UEFI
77. GRUB2
78. Kernel Management
79. initramfs
80. Emergency Mode
81. Rescue Mode
82. System Recovery

## PART 11: AUTOMATION AND SCHEDULING
83. cron
84. crontab
85. at
86. systemd timers
87. Shell Scripting
88. Ansible Introduction

## PART 12: ADVANCED ADMINISTRATION
89. Kernel Modules
90. Device Management
91. udev
92. NFS
93. Samba
94. SELinux Troubleshooting
95. Containers and Podman
96. System Performance
97. System Hardening
98. Complete Ubuntu-to-Red Hat Command Comparison

---

# PART 1: RED HAT FUNDAMENTALS

# 1. INTRODUCTION TO RED HAT LINUX

Red Hat Enterprise Linux (RHEL) is an enterprise Linux distribution developed by Red Hat.

It is commonly used for:

- Enterprise servers.
- Database servers.
- Web hosting.
- Virtualization.
- Cloud infrastructure.
- Network services.
- Security infrastructure.
- Container platforms.

Unlike Ubuntu, which belongs to the Debian family, RHEL belongs to the Red Hat family.

Both use the Linux kernel and share most fundamental Linux concepts.

The major differences are often found in:

1. Package management.
2. Package formats.
3. Repository management.
4. Network management.
5. Authentication management.
6. Firewall administration.
7. Security management.
8. Default filesystem choices.
9. Configuration management tools.

# 2. RED HAT DISTRIBUTION FAMILY

The Red Hat ecosystem includes several distributions.

| Distribution | Description |
|---|---|
| RHEL | Enterprise Linux maintained by Red Hat |
| Rocky Linux | Enterprise-compatible Linux distribution |
| AlmaLinux | Enterprise-compatible Linux distribution |
| Fedora | Community distribution with newer technologies |

### Important distinction

RHEL, Rocky Linux and AlmaLinux share many administration tools and concepts.

Fedora is related but may introduce newer features and different defaults.

This document focuses mainly on the RHEL-compatible administration model.

# 3. UBUNTU VS RED HAT ARCHITECTURE

| Ubuntu | Red Hat equivalent |
|---|---|
| Debian family | Red Hat family |
| `.deb` packages | `.rpm` packages |
| APT | DNF |
| dpkg | RPM |
| `/etc/apt/` | `/etc/dnf/` |
| `/etc/apt/sources.list` | Repository files under `/etc/yum.repos.d/` |
| UFW | firewalld |
| `ufw` | `firewall-cmd` |
| AppArmor | SELinux |
| `aa-status` | `getenforce` |
| `netplan` | NetworkManager |
| `netplan apply` | `nmcli` / `nmcli connection up` |
| `adduser` | `useradd` |
| `addgroup` | `groupadd` |
| `deluser` | `userdel` |
| `adduser USER GROUP` | `usermod -aG GROUP USER` |
| `visudo` | `visudo` |
| `sudo` group | `wheel` group |
| `/etc/pam.d/` | `/etc/pam.d/` with authselect-managed configuration |
| `apt update` | `dnf makecache` / `dnf check-update` |
| `apt upgrade` | `dnf upgrade` |
| `apt install` | `dnf install` |
| `apt remove` | `dnf remove` |
| `apt purge` | `dnf remove` plus manual configuration cleanup |
| `dpkg -l` | `rpm -qa` |
| `dpkg -L` | `rpm -ql` |
| `dpkg -S` | `rpm -qf` |
| `journalctl` | `journalctl` |
| `systemctl` | `systemctl` |
| `cron` | `cron` / `cronie` |
| `systemd` | `systemd` |
| `ss` | `ss` |
| `ip` | `ip` |
| `mount` | `mount` |
| `/etc/fstab` | `/etc/fstab` |
| LVM | LVM |
| ext4 | XFS / ext4 |
| GRUB | GRUB2 |
| `update-grub` | `grub2-mkconfig` |
| `update-initramfs` | `dracut` |
| `unattended-upgrades` | `dnf-automatic` |
| `update-alternatives` | `alternatives` |

Important: These are functional equivalents, not necessarily identical implementations.

# 4. IDENTIFYING THE RED HAT DISTRIBUTION

On Ubuntu, you probably use:

```bash
cat /etc/os-release
```

The same command works on Red Hat.

```bash
cat /etc/os-release
```

Display the kernel version:

```bash
uname -r
```

Display the architecture:

```bash
uname -m
```

Display system information:

```bash
hostnamectl
```

Check the installed Red Hat release package:

```bash
rpm -q redhat-release
```

On Rocky Linux:

```bash
rpm -q rocky-release
```

On AlmaLinux:

```bash
rpm -q almalinux-release
```

Check the installed operating system release information:

```bash
cat /etc/redhat-release
```

Note: `/etc/redhat-release` is commonly provided for compatibility by RHEL-compatible distributions.

# 5. IMPORTANT RED HAT DIRECTORIES

| Directory | Purpose |
|---|---|
| `/etc/` | System configuration |
| `/etc/sysconfig/` | Configuration used by various system components |
| `/etc/dnf/` | DNF configuration |
| `/etc/yum.repos.d/` | Repository definitions |
| `/etc/firewalld/` | Firewall configuration |
| `/etc/selinux/` | SELinux configuration |
| `/etc/ssh/` | SSH configuration |
| `/etc/pam.d/` | PAM service configurations |
| `/etc/authselect/` | Authselect configuration and custom profiles |
| `/etc/systemd/` | Systemd unit configuration |
| `/usr/lib/systemd/` | Vendor-provided systemd units |
| `/var/lib/` | Variable application data |
| `/var/log/` | System and application logs |
| `/var/cache/` | Cached application data |
| `/var/lib/rpm/` | RPM package database |
| `/usr/bin/` | User commands |
| `/usr/sbin/` | System administration commands |
| `/boot/` | Kernel and boot-related files |
| `/boot/grub2/` | GRUB configuration on BIOS systems |
| `/boot/efi/` | EFI system partition mount point, when used |

# 6. ROOT USER AND PRIVILEGE MANAGEMENT

The root user is the administrative user with UID 0.

Check your current user:

```bash
whoami
```

Check your UID and groups:

```bash
id
```

Switch to root:

```bash
su -
```

Run a command as root:

```bash
sudo command
```

Check sudo permissions:

```bash
sudo -l
```

Red Hat generally uses the `wheel` group for administrative sudo access.

We will examine this in the authentication section.

---

# PART 2: PACKAGE MANAGEMENT

# 7. UNDERSTANDING RPM

RPM means Red Hat Package Manager.

It is the package format and low-level package management system used by Red Hat-based distributions.

Ubuntu uses `.deb` packages.

Red Hat uses `.rpm` packages.

Example:

```text
nginx-1.26.0-1.el9.x86_64.rpm
```

Breaking down the filename:

| Component | Meaning |
|---|---|
| nginx | Package name |
| 1.26.0 | Package version |
| 1 | Package release |
| el9 | Enterprise Linux 9 build target |
| x86_64 | Processor architecture |
| rpm | Package format |

RPM manages:

- Package installation.
- Package removal.
- Package upgrades.
- Package verification.
- Package ownership.
- Package metadata.
- Installed package database.

Important distinction:

RPM does not automatically resolve dependencies like DNF.

DNF uses RPM underneath while providing dependency resolution and repository management.

# 8. UNDERSTANDING DNF

DNF means Dandified YUM.

It is the high-level package manager used by modern RHEL-based distributions.

Ubuntu equivalent:

```bash
apt
```

Red Hat equivalent:

```bash
dnf
```

DNF handles:

- Installing software.
- Removing software.
- Updating packages.
- Resolving dependencies.
- Searching repositories.
- Managing repositories.
- Managing package groups.
- Package history.

Install a package:

```bash
sudo dnf install nginx
```

This downloads the package and its required dependencies from enabled repositories.

# 9. DNF COMMANDS AND OPTIONS

## 9.1 Update repository metadata

Ubuntu:

```bash
sudo apt update
```

Red Hat:

```bash
sudo dnf makecache
```

This downloads and caches repository metadata.

## 9.2 Check available updates

```bash
sudo dnf check-update
```

This checks whether installed packages have newer versions available.

A return code of 100 can indicate that updates are available. It is not necessarily an error.

## 9.3 Upgrade packages

Ubuntu:

```bash
sudo apt upgrade
```

Red Hat:

```bash
sudo dnf upgrade
```

Upgrade all installed packages:

```bash
sudo dnf upgrade -y
```

The `-y` option automatically answers yes to confirmation prompts.

## 9.4 Install a package

```bash
sudo dnf install nginx
```

Install multiple packages:

```bash
sudo dnf install nginx vim git curl
```

Install without interactive confirmation:

```bash
sudo dnf install -y nginx
```

## 9.5 Remove a package

```bash
sudo dnf remove nginx
```

Remove multiple packages:

```bash
sudo dnf remove nginx vim
```

DNF normally removes dependencies that are no longer required when appropriate.

## 9.6 Search for packages

```bash
dnf search nginx
```

Search by package name:

```bash
dnf list nginx
```

## 9.7 Display package information

```bash
dnf info nginx
```

Display information about an installed package:

```bash
dnf info installed nginx
```

## 9.8 List installed packages

```bash
dnf list installed
```

List available packages:

```bash
dnf list available
```

List all packages:

```bash
dnf list all
```

## 9.9 Find which package provides a command

Ubuntu:

```bash
apt-file search command
```

Red Hat:

```bash
dnf provides /usr/bin/curl
```

Example:

```bash
dnf provides /usr/bin/semanage
```

This identifies which package provides the specified file.

## 9.10 Download a package without installing

```bash
dnf download nginx
```

The `dnf download` command may require the `dnf-plugins-core` package.

Install it:

```bash
sudo dnf install dnf-plugins-core
```

## 9.11 Clean package cache

```bash
sudo dnf clean all
```

Clean only metadata:

```bash
sudo dnf clean metadata
```

Clean downloaded packages:

```bash
sudo dnf clean packages
```

## 9.12 Reinstall a package

```bash
sudo dnf reinstall nginx
```

## 9.13 Upgrade one package

```bash
sudo dnf upgrade nginx
```

## 9.14 Download and install local RPM

```bash
sudo dnf install ./package.rpm
```

DNF attempts to resolve dependencies using enabled repositories.

## 9.15 Useful DNF options

| Option | Purpose |
|---|---|
| `-y` | Automatically answer yes |
| `-q` | Quiet output |
| `-v` | Verbose output |
| `-C` | Use cached metadata only |
| `--refresh` | Refresh metadata before operation |
| `--allowerasing` | Permit removal of installed packages to resolve dependencies |
| `--skip-broken` | Skip packages with broken dependencies |
| `--downloadonly` | Download without installing |
| `--assumeno` | Automatically answer no |
| `--setopt` | Override configuration options |
| `--disablerepo` | Temporarily disable a repository |
| `--enablerepo` | Temporarily enable a repository |
| `--exclude` | Exclude selected packages |

Example:

```bash
sudo dnf upgrade --refresh
```

Example excluding a package:

```bash
sudo dnf upgrade --exclude=kernel*
```

Use exclusion options carefully because they may leave important security updates unapplied.

# 10. UNDERSTANDING RPM COMMANDS

RPM is the lower-level package manager.

Ubuntu equivalent:

```bash
dpkg
```

## 10.1 Install an RPM package

```bash
sudo rpm -ivh package.rpm
```

Options:

- `-i`: Install.
- `-v`: Verbose output.
- `-h`: Display progress hashes.

However, use DNF for normal installation because RPM does not resolve dependencies automatically.

## 10.2 Upgrade an RPM package

```bash
sudo rpm -Uvh package.rpm
```

## 10.3 Remove an RPM package

```bash
sudo rpm -e package-name
```

## 10.4 Query installed packages

```bash
rpm -qa
```

Equivalent Ubuntu command:

```bash
dpkg -l
```

Search for a package:

```bash
rpm -qa | grep nginx
```

## 10.5 Display package information

```bash
rpm -qi nginx
```

## 10.6 List package files

```bash
rpm -ql nginx
```

Ubuntu equivalent:

```bash
dpkg -L nginx
```

## 10.7 Identify which package owns a file

```bash
rpm -qf /usr/bin/curl
```

Ubuntu equivalent:

```bash
dpkg -S /usr/bin/curl
```

## 10.8 List package documentation

```bash
rpm -qd nginx
```

## 10.9 List package configuration files

```bash
rpm -qc nginx
```

## 10.10 Check whether a package is installed

```bash
rpm -q nginx
```

## 10.11 Verify installed package files

```bash
rpm -V nginx
```

This checks installed package files against information recorded in the RPM database.

We will examine verification in detail.

---

# 11. PACKAGE VERIFICATION AND INTEGRITY

This is especially important for Linux system administration and cybersecurity.

When installing software, you should verify:

1. Where the package came from.
2. Whether the repository is trusted.
3. Whether its digital signature is valid.
4. Whether its files have changed unexpectedly.
5. Whether the package is signed by an expected publisher.

## 11.1 Verify an installed package

```bash
rpm -V nginx
```

RPM compares installed files with recorded package metadata.

A line of verification output contains indicators describing differences.

Important verification indicators:

| Character | Meaning |
|---|---|
| S | File size changed |
| M | File mode or file type changed |
| 5 | Digest changed |
| D | Device major/minor number changed |
| L | Symbolic link target changed |
| U | User ownership changed |
| G | Group ownership changed |
| T | Modification time changed |
| P | File capabilities changed |
| . | Attribute matches |

Example:

```text
S.5....T.  /etc/example.conf
```

This indicates differences in file size, digest and modification time.

Important:

A changed configuration file is not automatically evidence of an attack. Administrators routinely modify configuration files.

## 11.2 Verify all installed packages

```bash
sudo rpm -Va
```

This checks files belonging to installed packages.

It may generate many results because configuration files and other files can legitimately change.

## 11.3 Verify an RPM package file

```bash
rpm -K package.rpm
```

This checks the package's available digest and signature information against trusted keys in the RPM key database.

## 11.4 Display package signatures

```bash
rpm -qi nginx
```

Inspect the signature information shown in package metadata.

You can also inspect a package file:

```bash
rpm -qp --info package.rpm
```

## 11.5 Check the package source repository

Display installed package information:

```bash
dnf info installed nginx
```

Display transaction history:

```bash
dnf history
```

Inspect a transaction:

```bash
dnf history info 5
```

Check which repositories are enabled:

```bash
dnf repolist
```

Display all repositories:

```bash
dnf repolist all
```

Important: An installed package's metadata does not always reliably establish the exact repository from which it originally came. DNF transaction history may provide additional evidence.

## 11.6 Verify repository GPG checking

Inspect repository configuration:

```bash
sudo nano /etc/yum.repos.d/example.repo
```

Important properties:

```ini
gpgcheck=1
repo_gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-example
```

Meaning:

| Property | Purpose |
|---|---|
| gpgcheck=1 | Verify RPM package signatures |
| repo_gpgcheck=1 | Verify repository metadata signatures, when supported |
| gpgkey | Identifies the public key used for verification |

Do not disable signature verification simply to make an installation succeed.

## 11.7 Display imported GPG keys

```bash
rpm -qa gpg-pubkey
```

Inspect an imported key:

```bash
rpm -qi gpg-pubkey
```

Only import keys from trusted, independently verified sources.

---

# 12. REPOSITORY MANAGEMENT

A repository is a location containing software packages and package metadata.

Ubuntu uses APT repositories.

Red Hat uses RPM repositories managed through DNF.

## 12.1 Repository configuration locations

Ubuntu:

```text
/etc/apt/sources.list
/etc/apt/sources.list.d/
```

Red Hat:

```text
/etc/yum.repos.d/
```

## 12.2 List enabled repositories

```bash
dnf repolist
```

List all repositories:

```bash
dnf repolist all
```

## 12.3 Display repository information

```bash
dnf repoinfo
```

Display information for a specific repository:

```bash
dnf repoinfo repository-name
```

## 12.4 Inspect repository configuration

```bash
ls -l /etc/yum.repos.d/
```

Open a repository file:

```bash
sudo nano /etc/yum.repos.d/example.repo
```

Example repository structure:

```ini
[example-repo]
name=Example Repository
baseurl=https://example.com/repository/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-example
```

Explanation:

| Property | Purpose |
|---|---|
| [example-repo] | Repository identifier |
| name | Human-readable name |
| baseurl | Repository location |
| enabled | Whether the repository is enabled |
| gpgcheck | Whether package signatures are checked |
| gpgkey | Public signing key location |

Other useful properties include:

```ini
mirrorlist=
metalink=
repo_gpgcheck=1
sslverify=1
```

## 12.5 Enable a repository

```bash
sudo dnf config-manager --set-enabled repository-name
```

## 12.6 Disable a repository

```bash
sudo dnf config-manager --set-disabled repository-name
```

The `config-manager` command is commonly supplied by `dnf-plugins-core` on RHEL-compatible systems.

## 12.7 Temporarily enable a repository

```bash
sudo dnf --enablerepo=repository-name install package-name
```

## 12.8 Temporarily disable a repository

```bash
sudo dnf --disablerepo=repository-name install package-name
```

## 12.9 Check which package is available from a repository

```bash
dnf repoquery --info nginx
```

List packages from a particular repository:

```bash
dnf repoquery --repoid=repository-name
```

The `repoquery` command may require DNF plugins depending on the distribution and release.

## 12.10 RHEL subscription management

RHEL commonly uses subscription management.

Check subscription status:

```bash
sudo subscription-manager status
```

List available repositories:

```bash
sudo subscription-manager repos --list
```

List enabled repositories:

```bash
sudo subscription-manager repos --list-enabled
```

Enable a repository:

```bash
sudo subscription-manager repos --enable=repository-id
```

Disable a repository:

```bash
sudo subscription-manager repos --disable=repository-id
```

Note:

Rocky Linux and AlmaLinux do not use the same RHEL subscription registration process for their ordinary community repositories.

---

# 13. PACKAGE GROUPS

A package group is a collection of related packages.

For example, a server administration group may contain several administration utilities.

List package groups:

```bash
dnf group list
```

Display group information:

```bash
dnf group info "Development Tools"
```

Install a package group:

```bash
sudo dnf group install "Development Tools"
```

Remove a package group:

```bash
sudo dnf group remove "Development Tools"
```

Ubuntu comparison:

```bash
sudo apt install build-essential
```

Red Hat comparison:

```bash
sudo dnf group install "Development Tools"
```

The contents of groups vary between distributions and releases.

---

# 14. PACKAGE HISTORY AND ROLLBACK

DNF records package transactions.

Display history:

```bash
sudo dnf history
```

Display transaction details:

```bash
sudo dnf history info 5
```

Undo a transaction:

```bash
sudo dnf history undo 5
```

Redo a transaction:

```bash
sudo dnf history redo 5
```

Important:

Undoing a transaction does not guarantee a complete restoration of the system.

Dependencies, repository availability and package versions can affect the result.

Use system backups or snapshots for important servers.

---

# PART 3: USERS AND AUTHENTICATION

# 15. USER MANAGEMENT

Linux user management works almost identically on Ubuntu and Red Hat.

Create a user:

```bash
sudo useradd charles
```

Set a password:

```bash
sudo passwd charles
```

Create a user with a home directory:

```bash
sudo useradd -m charles
```

Create a user with a specific shell:

```bash
sudo useradd -m -s /bin/bash charles
```

Create a user with a specified UID:

```bash
sudo useradd -u 1500 charles
```

Display user information:

```bash
id charles
```

Display user details:

```bash
getent passwd charles
```

Modify a user:

```bash
sudo usermod -s /bin/bash charles
```

Delete a user:

```bash
sudo userdel charles
```

Delete a user and home directory:

```bash
sudo userdel -r charles
```

Important:

`useradd` is the low-level account creation command on both distributions. Red Hat systems commonly use it directly.

---

# 16. GROUP MANAGEMENT

Create a group:

```bash
sudo groupadd developers
```

Create a system group:

```bash
sudo groupadd -r application
```

Display group information:

```bash
getent group developers
```

Add a user to a group:

```bash
sudo usermod -aG developers charles
```

Remove a user from a supplementary group:

```bash
sudo gpasswd -d charles developers
```

Delete a group:

```bash
sudo groupdel developers
```

Display the groups of a user:

```bash
groups charles
```

Important:

Use `-aG` when adding a supplementary group. Using `-G` without `-a` can replace the user's existing supplementary group list.

---

# 17. PASSWORD MANAGEMENT

Set a password:

```bash
sudo passwd charles
```

Lock an account password:

```bash
sudo passwd -l charles
```

Unlock:

```bash
sudo passwd -u charles
```

Display password status:

```bash
sudo passwd -S charles
```

Set password expiration:

```bash
sudo chage -M 90 charles
```

Set minimum password age:

```bash
sudo chage -m 7 charles
```

Set password warning period:

```bash
sudo chage -W 7 charles
```

Display password aging:

```bash
sudo chage -l charles
```

Force password change on next login:

```bash
sudo chage -d 0 charles
```

---

# 18. SUDO AND THE WHEEL GROUP

Ubuntu commonly uses the `sudo` group.

Red Hat commonly uses the `wheel` group.

The wheel group is a special administrative group that can be authorized to execute commands through sudo.

Check group membership:

```bash
id charles
```

Add a user to wheel:

```bash
sudo usermod -aG wheel charles
```

Inspect sudo configuration:

```bash
sudo visudo
```

A common configuration line is:

```text
%wheel ALL=(ALL) ALL
```

Meaning:

| Component | Meaning |
|---|---|
| %wheel | Members of wheel |
| ALL | On all hosts |
| (ALL) | May run commands as any user |
| ALL | May run any command |

Check sudo permissions:

```bash
sudo -l
```

Verify the sudoers file:

```bash
sudo visudo -c
```

Allow wheel users to run sudo without a password:

```text
%wheel ALL=(ALL) NOPASSWD: ALL
```

Warning: Passwordless administrative access increases security risk.

Use `/etc/sudoers.d/` for separate administrator configurations:

```bash
sudo visudo -f /etc/sudoers.d/administrators
```

---

# 19. PAM AUTHENTICATION

PAM means Pluggable Authentication Modules.

PAM provides a common authentication framework used by Linux applications.

It controls authentication for services such as:

- Login.
- SSH.
- Sudo.
- Password changes.
- Su.
- Other PAM-aware applications.

Ubuntu and Red Hat both use PAM.

Important directory:

```text
/etc/pam.d/
```

Display PAM configuration files:

```bash
ls /etc/pam.d/
```

Inspect SSH authentication:

```bash
sudo nano /etc/pam.d/sshd
```

Inspect sudo authentication:

```bash
sudo nano /etc/pam.d/sudo
```

Important PAM control types:

| Control | Meaning |
|---|---|
| required | Failure is recorded, but processing continues |
| requisite | Failure immediately stops processing |
| sufficient | Success can satisfy the stack if no earlier required failure exists |
| optional | Result is generally not decisive |
| include | Includes another PAM configuration stack |
| substack | Includes another stack with separate control-flow behavior |

PAM module categories:

| Category | Purpose |
|---|---|
| auth | Authentication |
| account | Account restrictions and validity |
| password | Password changes |
| session | Session setup and cleanup |

Important:

Do not casually edit PAM files. A mistake can prevent users, including administrators, from logging in.

---

# 20. AUTHSELECT

Authselect is a Red Hat tool for managing PAM and NSS configurations.

It is an important difference between Ubuntu and Red Hat.

Ubuntu generally manages PAM configuration directly.

Red Hat commonly uses authselect to generate and maintain authentication configurations.

Install if required:

```bash
sudo dnf install authselect
```

Display current configuration:

```bash
authselect current
```

List available profiles:

```bash
authselect list
```

Display profile features:

```bash
authselect list-features sssd
```

Select a profile:

```bash
sudo authselect select sssd
```

Apply a profile with a feature:

```bash
sudo authselect select sssd with-mkhomedir
```

Verify configuration:

```bash
sudo authselect check
```

Create a custom profile:

```bash
sudo authselect create-profile custom-profile -b sssd
```

Select it:

```bash
sudo authselect select custom/custom-profile
```

Important:

Use authselect rather than manually modifying generated PAM files.

Some PAM files may contain warnings indicating that manual changes will be overwritten.

Custom profiles are appropriate when you need to maintain your own authentication configuration.

---

# 21. SSH AUTHENTICATION

SSH configuration is largely the same on Ubuntu and Red Hat.

Install OpenSSH server:

```bash
sudo dnf install openssh-server
```

Start and enable:

```bash
sudo systemctl enable --now sshd
```

Check status:

```bash
systemctl status sshd
```

Main configuration:

```text
/etc/ssh/sshd_config
```

Inspect:

```bash
sudo nano /etc/ssh/sshd_config
```

Important settings:

```text
Port 22
PermitRootLogin no
PasswordAuthentication yes
PubkeyAuthentication yes
```

Test configuration:

```bash
sudo sshd -t
```

Reload service:

```bash
sudo systemctl reload sshd
```

View supported authentication methods and algorithms:

```bash
ssh -Q key
ssh -Q cipher
ssh -Q mac
ssh -Q kex
```

Remember:

On Ubuntu the SSH service is commonly named `ssh`.

On Red Hat it is commonly named `sshd`.

---

# 22. PASSWORD POLICIES

Red Hat can manage password quality, password aging and account lockout through PAM modules and related authentication configuration.

Important configuration locations:

```text
/etc/security/pwquality.conf
/etc/security/faillock.conf
/etc/login.defs
```

Install password quality support if necessary:

```bash
sudo dnf install libpwquality
```

Inspect password quality configuration:

```bash
sudo nano /etc/security/pwquality.conf
```

Example settings:

```ini
minlen = 12
minclass = 3
```

These specify a minimum password length and minimum character-class requirements.

Inspect account lockout configuration:

```bash
sudo nano /etc/security/faillock.conf
```

Check failed login records:

```bash
sudo faillock --user charles
```

Reset failed login records:

```bash
sudo faillock --user charles --reset
```

The effective policy also depends on PAM module configuration and the authentication profile.

---

# 23. USER AND GROUP CONFIGURATION FILES

These files are shared Linux fundamentals.

| File | Purpose |
|---|---|
| `/etc/passwd` | User account information |
| `/etc/shadow` | Password hashes and password aging |
| `/etc/group` | Group information |
| `/etc/gshadow` | Secure group information |
| `/etc/login.defs` | Login defaults |
| `/etc/sudoers` | Sudo configuration |
| `/etc/sudoers.d/` | Additional sudo configurations |
| `/etc/pam.d/` | PAM service configurations |
| `/etc/authselect/` | Authselect profiles and configuration |

Display user information:

```bash
cat /etc/passwd
```

Display groups:

```bash
cat /etc/group
```

Do not expose `/etc/shadow` contents unnecessarily.

---

# PART 4: FILE SYSTEM AND STORAGE

# 24. LINUX FILE SYSTEM HIERARCHY

The Linux filesystem hierarchy is almost identical on Ubuntu and Red Hat.

| Directory | Purpose |
|---|---|
| `/` | Root of the filesystem |
| `/bin` | Essential user commands; commonly merged into `/usr/bin` |
| `/sbin` | Essential system commands; commonly merged into `/usr/sbin` |
| `/boot` | Boot files and kernel |
| `/dev` | Device files |
| `/etc` | Configuration |
| `/home` | User home directories |
| `/root` | Root user's home |
| `/lib` | Essential libraries; commonly merged into `/usr/lib` |
| `/media` | Removable media mount points |
| `/mnt` | Temporary mount point |
| `/opt` | Optional software |
| `/proc` | Process and kernel information |
| `/run` | Runtime system data |
| `/srv` | Service data |
| `/sys` | Kernel and device information |
| `/tmp` | Temporary files |
| `/usr` | User applications and libraries |
| `/var` | Variable data and logs |

---

# 25. FILE SYSTEM TYPES

Red Hat commonly uses XFS as its default filesystem.

Ubuntu commonly uses ext4.

Other filesystems include:

| Filesystem | Purpose |
|---|---|
| XFS | High-performance journaling filesystem |
| ext4 | General-purpose Linux filesystem |
| Btrfs | Copy-on-write filesystem with snapshots and subvolumes |
| VFAT | FAT-compatible filesystem |
| NTFS | Windows filesystem |
| NFS | Network filesystem |
| tmpfs | Memory-backed temporary filesystem |
| ISO9660 | Optical-disc filesystem |
| swap | Virtual memory area |

Display filesystems:

```bash
lsblk -f
```

Display mounted filesystems:

```bash
findmnt
```

Display filesystem usage:

```bash
df -hT
```

Display filesystem UUIDs:

```bash
blkid
```

---

# 26. PARTITION MANAGEMENT

The same Linux disk-management commands work on both distributions.

Display disks:

```bash
lsblk
```

Display partition tables:

```bash
sudo fdisk -l
```

Create a partition:

```bash
sudo fdisk /dev/sdb
```

For modern partition management:

```bash
sudo parted /dev/sdb
```

Display block devices:

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
```

Important:

Partitioning can destroy existing data. Always identify the correct disk before modifying it.

---

# 27. MOUNTING AND UNMOUNTING

Mount a filesystem:

```bash
sudo mount /dev/sdb1 /mnt
```

Unmount:

```bash
sudo umount /mnt
```

Mount by UUID:

```bash
sudo mount UUID=your-uuid /mnt
```

Display mounted filesystems:

```bash
findmnt
```

Display filesystem information:

```bash
df -hT
```

---

# 28. PERSISTENT MOUNTING WITH FSTAB

Both Ubuntu and Red Hat use:

```text
/etc/fstab
```

This file defines filesystems that should be mounted automatically.

Inspect:

```bash
sudo nano /etc/fstab
```

Example:

```text
UUID=your-uuid /data xfs defaults 0 0
```

Fields:

| Field | Meaning |
|---|---|
| UUID | Filesystem identifier |
| /data | Mount point |
| xfs | Filesystem type |
| defaults | Mount options |
| 0 | Dump setting |
| 0 | Filesystem check setting |

Create the mount point:

```bash
sudo mkdir -p /data
```

Test the configuration:

```bash
sudo findmnt --verify
```

Apply mounts:

```bash
sudo mount -a
```

Check:

```bash
findmnt /data
```

Important:

Red Hat often uses XFS, so use the correct filesystem type in `/etc/fstab`.

---

# 29. LVM - LOGICAL VOLUME MANAGEMENT

LVM works on both Ubuntu and Red Hat.

It allows storage to be managed more flexibly than traditional fixed partitions.

LVM consists of:

1. Physical Volume (PV).
2. Volume Group (VG).
3. Logical Volume (LV).

Architecture:

```text
Physical Disk / Partition
        |
        v
Physical Volume (PV)
        |
        v
Volume Group (VG)
        |
        v
Logical Volume (LV)
        |
        v
Filesystem
        |
        v
Mount Point
```

Install LVM tools:

```bash
sudo dnf install lvm2
```

Create a physical volume:

```bash
sudo pvcreate /dev/sdb
```

Display physical volumes:

```bash
sudo pvs
```

Create a volume group:

```bash
sudo vgcreate vg_data /dev/sdb
```

Display volume groups:

```bash
sudo vgs
```

Create a logical volume:

```bash
sudo lvcreate -L 10G -n lv_data vg_data
```

Display logical volumes:

```bash
sudo lvs
```

Create an XFS filesystem:

```bash
sudo mkfs.xfs /dev/vg_data/lv_data
```

Create mount point:

```bash
sudo mkdir -p /data
```

Mount:

```bash
sudo mount /dev/vg_data/lv_data /data
```

Important:

LVM is especially useful when you need to expand storage without rebuilding the entire storage layout.

---

# 30. SWAP MANAGEMENT

Swap is storage used as an extension of physical memory.

Display swap:

```bash
swapon --show
```

Display memory:

```bash
free -h
```

Create a swap file:

```bash
sudo fallocate -l 2G /swapfile
```

Set permissions:

```bash
sudo chmod 600 /swapfile
```

Format as swap:

```bash
sudo mkswap /swapfile
```

Enable:

```bash
sudo swapon /swapfile
```

Make persistent:

```text
/swapfile none swap defaults 0 0
```

Add that line to `/etc/fstab`.

Disable:

```bash
sudo swapoff /swapfile
```

---

# 31. DISK USAGE AND QUOTAS

Check disk usage:

```bash
df -h
```

Check filesystem type:

```bash
df -hT
```

Check directory usage:

```bash
du -sh /var/log
```

Display largest directories:

```bash
sudo du -h --max-depth=1 /var
```

Disk quotas allow administrators to restrict how much storage users can consume.

Install quota utilities:

```bash
sudo dnf install quota
```

Display quota:

```bash
quota -u charles
```

Check quota status:

```bash
sudo repquota -a
```

Quota configuration depends on the filesystem and mount options.

For XFS, quota management is commonly performed with XFS-specific tools such as:

```bash
sudo xfs_quota -x -c 'report -h' /data
```

---

# 32. XFS ADMINISTRATION

XFS is commonly used as the default filesystem on RHEL.

Create an XFS filesystem:

```bash
sudo mkfs.xfs /dev/sdb1
```

Display XFS information:

```bash
sudo xfs_info /data
```

Check filesystem metadata:

```bash
sudo xfs_db -r /dev/sdb1
```

Repair an unmounted XFS filesystem:

```bash
sudo xfs_repair /dev/sdb1
```

Important:

XFS cannot be shrunk using normal XFS tools.

It supports online growth:

```bash
sudo xfs_growfs /data
```

You must first expand the underlying partition or logical volume where necessary.

Do not run filesystem repair on a mounted filesystem unless the tool explicitly supports the operation.

---

# PART 5: PERMISSIONS AND ACCESS CONTROL

# 33. LINUX PERMISSIONS

Linux permissions work the same way on Ubuntu and Red Hat.

There are three permission categories:

| Category | Meaning |
|---|---|
| u | Owner |
| g | Group |
| o | Others |

Permission types:

| Permission | File | Directory |
|---|---|---|
| Read (r) | Read file contents | List directory entries |
| Write (w) | Modify file contents | Create, delete or rename entries |
| Execute (x) | Execute a file | Enter/traverse directory |

Display permissions:

```bash
ls -l
```

Change permissions:

```bash
chmod 755 file
```

Change ownership:

```bash
sudo chown charles file
```

Change group:

```bash
sudo chgrp developers file
```

Change owner and group:

```bash
sudo chown charles:developers file
```

---

# 34. UMASK

Umask determines which permission bits are removed from newly created files and directories.

Display current umask:

```bash
umask
```

Display symbolic format:

```bash
umask -S
```

Set umask:

```bash
umask 027
```

Persistent user configuration may be placed in:

```text
~/.bashrc
~/.bash_profile
```

System-wide login defaults:

```text
/etc/profile
/etc/bashrc
```

Common values:

| Umask | General effect |
|---|---|
| 022 | Common default for ordinary users |
| 027 | More restrictive group and other permissions |
| 077 | Restricts access to the owner |

Remember:

Default file permissions are normally 666 before umask.

Default directory permissions are normally 777 before umask.

---

# 35. ACCESS CONTROL LISTS (ACL)

ACL provides more detailed permission management than ordinary Linux ownership and permission bits.

Install ACL tools:

```bash
sudo dnf install acl
```

Display ACL:

```bash
getfacl file
```

Grant a user read and write permission:

```bash
sudo setfacl -m u:charles:rw file
```

Grant a group access:

```bash
sudo setfacl -m g:developers:rwx /data
```

Set default ACL:

```bash
sudo setfacl -d -m g:developers:rwx /data
```

Remove an ACL:

```bash
sudo setfacl -x u:charles file
```

Remove all ACL entries:

```bash
sudo setfacl -b file
```

---

# 36. SUID, SGID AND STICKY BIT

These special permission bits are identical on Ubuntu and Red Hat.

SUID:

```bash
chmod u+s file
```

SGID:

```bash
chmod g+s directory
```

Sticky bit:

```bash
chmod +t directory
```

Common example:

```bash
ls -ld /tmp
```

The `/tmp` directory commonly has permissions similar to:

```text
drwxrwxrwt
```

The sticky bit prevents ordinary users from deleting files belonging to other users in that shared directory, subject to directory permissions and privileges.

---

# 37. SELINUX

SELinux means Security-Enhanced Linux.

It provides Mandatory Access Control (MAC).

Unlike traditional Linux permissions, SELinux uses security labels and policies to control what processes can access.

This is one of the biggest security differences between Ubuntu and Red Hat.

Ubuntu commonly uses AppArmor.

Red Hat commonly uses SELinux.

## 37.1 Check SELinux status

```bash
getenforce
```

Possible results:

```text
Enforcing
Permissive
Disabled
```

Display detailed status:

```bash
sestatus
```

## 37.2 SELinux modes

| Mode | Meaning |
|---|---|
| Enforcing | Policies are enforced |
| Permissive | Violations are logged but not blocked |
| Disabled | SELinux is disabled |

## 37.3 Change mode temporarily

Set permissive:

```bash
sudo setenforce 0
```

Set enforcing:

```bash
sudo setenforce 1
```

Check:

```bash
getenforce
```

## 37.4 Persistent SELinux configuration

Main configuration:

```text
/etc/selinux/config
```

Edit:

```bash
sudo nano /etc/selinux/config
```

Example:

```ini
SELINUX=enforcing
SELINUXTYPE=targeted
```

Changing SELinux from disabled to enabled may require a relabel and reboot.

Prefer enforcing mode rather than disabling SELinux.

## 37.5 View SELinux labels

```bash
ls -Z
```

View process labels:

```bash
ps -eZ
```

View file contexts:

```bash
matchpathcon /var/www/html
```

## 37.6 Restore default file labels

```bash
sudo restorecon -Rv /var/www/html
```

## 37.7 Change a file context

```bash
sudo semanage fcontext -a -t httpd_sys_content_t '/web(/.*)?'
```

Apply the context:

```bash
sudo restorecon -Rv /web
```

## 37.8 Install SELinux management tools

```bash
sudo dnf install policycoreutils-python-utils
```

Display SELinux booleans:

```bash
getsebool -a
```

Change a boolean:

```bash
sudo setsebool -P httpd_can_network_connect on
```

The `-P` option makes the setting persistent.

## 37.9 Investigate SELinux denials

Install troubleshooting tools:

```bash
sudo dnf install setroubleshoot-server
```

Search audit logs:

```bash
sudo ausearch -m AVC -ts recent
```

Display recent SELinux-related alerts:

```bash
sudo sealert -a /var/log/audit/audit.log
```

Important:

Do not disable SELinux simply because an application cannot access a file. Investigate labels, booleans and audit messages first.

---

# PART 6: NETWORK ADMINISTRATION

# 38. NETWORK INTERFACES

Ubuntu and Red Hat both use the Linux networking commands.

Display interfaces:

```bash
ip link show
```

Display addresses:

```bash
ip addr show
```

Display routing:

```bash
ip route
```

Display interface statistics:

```bash
ip -s link
```

---

# 39. NETWORKMANAGER

NetworkManager is commonly used to manage network connections on Red Hat.

Ubuntu may use Netplan with NetworkManager or systemd-networkd as the backend.

Red Hat generally uses NetworkManager.

Check its status:

```bash
systemctl status NetworkManager
```

Start it:

```bash
sudo systemctl start NetworkManager
```

Enable at boot:

```bash
sudo systemctl enable NetworkManager
```

NetworkManager manages:

- Ethernet connections.
- Wi-Fi connections.
- Static IP addresses.
- DHCP.
- DNS settings.
- Routing.
- Network profiles.

# 40. NMCLI

`nmcli` is the command-line interface for NetworkManager.

It is one of the most important Red Hat networking tools.

## 40.1 Display device status

```bash
nmcli device status
```

## 40.2 Display network connections

```bash
nmcli connection show
```

## 40.3 Display active connections

```bash
nmcli connection show --active
```

## 40.4 Display device information

```bash
nmcli device show
```

## 40.5 Create an Ethernet connection

```bash
sudo nmcli connection add type ethernet ifname ens33 con-name static-ethernet
```

## 40.6 Configure a static IPv4 address

```bash
sudo nmcli connection modify static-ethernet \
ipv4.method manual \
ipv4.addresses 192.168.1.100/24 \
ipv4.gateway 192.168.1.1 \
ipv4.dns 8.8.8.8
```

## 40.7 Activate the connection

```bash
sudo nmcli connection up static-ethernet
```

## 40.8 Configure DHCP

```bash
sudo nmcli connection modify static-ethernet ipv4.method auto
```

Activate:

```bash
sudo nmcli connection up static-ethernet
```

## 40.9 Disconnect a connection

```bash
sudo nmcli connection down static-ethernet
```

## 40.10 Delete a connection

```bash
sudo nmcli connection delete static-ethernet
```

---

# 41. DNS CONFIGURATION

Ubuntu and Red Hat both use DNS for hostname resolution.

Inspect:

```bash
cat /etc/resolv.conf
```

NetworkManager may manage DNS settings automatically.

Display DNS information:

```bash
nmcli device show
```

Set DNS:

```bash
sudo nmcli connection modify static-ethernet ipv4.dns "8.8.8.8 1.1.1.1"
```

Apply:

```bash
sudo nmcli connection up static-ethernet
```

Test DNS:

```bash
getent hosts example.com
```

Use:

```bash
dig example.com
```

The `dig` command may require:

```bash
sudo dnf install bind-utils
```

---

# 42. HOSTNAME MANAGEMENT

Display hostname:

```bash
hostname
```

Display detailed information:

```bash
hostnamectl
```

Change hostname:

```bash
sudo hostnamectl set-hostname server01.example.com
```

Verify:

```bash
hostnamectl
```

This is the same on Ubuntu.

---

# 43. ROUTING

Display routing table:

```bash
ip route
```

Display routing rules:

```bash
ip rule
```

Add a temporary route:

```bash
sudo ip route add 192.168.2.0/24 via 192.168.1.1
```

Delete a route:

```bash
sudo ip route del 192.168.2.0/24
```

For persistent routes, configure the NetworkManager connection.

Example:

```bash
sudo nmcli connection modify static-ethernet \
+ipv4.routes "192.168.2.0/24 192.168.1.1"
```

Apply:

```bash
sudo nmcli connection up static-ethernet
```

---

# PART 7: FIREWALL AND SECURITY

# 44. FIREWALLD

Firewalld is the common firewall management service on Red Hat.

Install:

```bash
sudo dnf install firewalld
```

Start and enable:

```bash
sudo systemctl enable --now firewalld
```

Check status:

```bash
sudo firewall-cmd --state
```

Main configuration:

```text
/etc/firewalld/firewalld.conf
```

---

# 45. FIREWALL-CMD

`firewall-cmd` is the command-line administration tool.

Display default zone:

```bash
firewall-cmd --get-default-zone
```

Display active zones:

```bash
firewall-cmd --get-active-zones
```

Display available zones:

```bash
firewall-cmd --get-zones
```

Display all rules:

```bash
firewall-cmd --list-all
```

Allow SSH:

```bash
sudo firewall-cmd --permanent --add-service=ssh
```

Allow HTTP:

```bash
sudo firewall-cmd --permanent --add-service=http
```

Allow HTTPS:

```bash
sudo firewall-cmd --permanent --add-service=https
```

Open port 8080:

```bash
sudo firewall-cmd --permanent --add-port=8080/tcp
```

Apply:

```bash
sudo firewall-cmd --reload
```

---

# 46. FIREWALL ZONES

Common zones:

| Zone | Purpose |
|---|---|
| drop | Silently drop incoming traffic |
| block | Reject incoming traffic |
| public | Public networks |
| external | External network |
| dmz | Demilitarized zone |
| work | Work network |
| home | Home network |
| internal | Internal network |
| trusted | Trust all network traffic |

Inspect public zone:

```bash
firewall-cmd --zone=public --list-all
```

Assign an interface:

```bash
sudo firewall-cmd --permanent --zone=public --add-interface=ens33
sudo firewall-cmd --reload
```

---

# 47. RICH RULES

Allow SSH from a specific IP:

```bash
sudo firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" source address="192.168.1.50" service name="ssh" accept'

sudo firewall-cmd --reload
```

Drop traffic from an IP:

```bash
sudo firewall-cmd --permanent --zone=public \
--add-rich-rule='rule family="ipv4" source address="192.168.1.100" drop'

sudo firewall-cmd --reload
```

List rich rules:

```bash
firewall-cmd --list-rich-rules
```

---

# 48. NAT AND MASQUERADING

Enable masquerading:

```bash
sudo firewall-cmd --permanent --zone=external --add-masquerade
```

Apply:

```bash
sudo firewall-cmd --reload
```

Check:

```bash
firewall-cmd --zone=external --query-masquerade
```

IP forwarding is also required for a Linux router.

Enable temporarily:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Make persistent:

```bash
sudo nano /etc/sysctl.d/99-ip-forward.conf
```

Add:

```ini
net.ipv4.ip_forward = 1
```

Apply:

```bash
sudo sysctl --system
```

---

# 49. SYSTEM-WIDE CRYPTOGRAPHIC POLICIES

This is a major Red Hat security feature.

Red Hat uses system-wide cryptographic policies to manage permitted cryptographic algorithms and protocols.

The command is:

```bash
update-crypto-policies
```

Display current policy:

```bash
update-crypto-policies --show
```

Common policies:

| Policy | Purpose |
|---|---|
| DEFAULT | General-purpose security |
| LEGACY | Compatibility with older cryptographic systems |
| FUTURE | Stricter cryptographic requirements |
| FIPS | FIPS-oriented cryptographic restrictions |

Set policy:

```bash
sudo update-crypto-policies --set DEFAULT
```

Set LEGACY:

```bash
sudo update-crypto-policies --set LEGACY
```

Set FUTURE:

```bash
sudo update-crypto-policies --set FUTURE
```

Important:

FIPS compliance involves more than selecting the FIPS policy. The system must also be configured according to the applicable FIPS requirements.

Configuration directory:

```text
/etc/crypto-policies/
```

Backend configurations:

```text
/etc/crypto-policies/back-ends/
```

---

# 50. AUTOMATIC SECURITY UPDATES

Ubuntu commonly uses:

```bash
unattended-upgrades
```

Red Hat uses:

```bash
dnf-automatic
```

Install:

```bash
sudo dnf install dnf-automatic
```

Configuration:

```text
/etc/dnf/automatic.conf
```

Edit:

```bash
sudo nano /etc/dnf/automatic.conf
```

Important settings include:

```ini
[commands]
upgrade_type = security
download_updates = yes
apply_updates = yes
```

The exact behavior depends on the selected configuration.

Enable automatic update timer:

```bash
sudo systemctl enable --now dnf-automatic.timer
```

Check timer:

```bash
systemctl status dnf-automatic.timer
```

Display scheduled timers:

```bash
systemctl list-timers
```

Important:

Automatic installation of updates should be planned carefully on production servers because updates can affect running services and require reboots.

---

# PART 8: SYSTEMD AND SERVICES

# 51. UNDERSTANDING SYSTEMD

Systemd is the system and service manager used by both Ubuntu and Red Hat.

It manages:

- Services.
- Sockets.
- Mounts.
- Timers.
- Targets.
- Devices.
- System startup.

Main commands are the same.

## 51.1 Check service status

```bash
systemctl status sshd
```

## 51.2 Start service

```bash
sudo systemctl start sshd
```

## 51.3 Stop service

```bash
sudo systemctl stop sshd
```

## 51.4 Restart service

```bash
sudo systemctl restart sshd
```

## 51.5 Reload service

```bash
sudo systemctl reload sshd
```

## 51.6 Enable at boot

```bash
sudo systemctl enable sshd
```

## 51.7 Enable and start together

```bash
sudo systemctl enable --now sshd
```

## 51.8 Disable at boot

```bash
sudo systemctl disable sshd
```

## 51.9 Mask a service

```bash
sudo systemctl mask service-name
```

Masking prevents a unit from being started through systemd.

Unmask:

```bash
sudo systemctl unmask service-name
```

## 51.10 List running services

```bash
systemctl list-units --type=service
```

List installed service unit files:

```bash
systemctl list-unit-files --type=service
```

---

# 52. SYSTEMD TARGETS

Targets are systemd units used to group other units and define system states.

Common targets:

| Target | Purpose |
|---|---|
| poweroff.target | Shut down the system |
| rescue.target | Rescue mode |
| multi-user.target | Multi-user command-line environment |
| graphical.target | Graphical environment |
| reboot.target | Reboot |
| emergency.target | Emergency shell |

Display current target:

```bash
systemctl get-default
```

Set default target:

```bash
sudo systemctl set-default multi-user.target
```

Set graphical target:

```bash
sudo systemctl set-default graphical.target
```

Display target dependencies:

```bash
systemctl list-dependencies multi-user.target
```

---

# 53. SYSTEMD UNIT FILES

Unit files define how systemd manages resources.

Common unit types:

| Extension | Purpose |
|---|---|
| .service | Service |
| .socket | Socket |
| .timer | Timer |
| .mount | Mount |
| .automount | Automatic mounting |
| .target | Target |
| .device | Device |
| .path | Path monitoring |
| .slice | Resource management |

Important locations:

```text
/usr/lib/systemd/system/
/etc/systemd/system/
/run/systemd/system/
```

Vendor-provided units commonly live under `/usr/lib/systemd/system/`.

Administrator-created units and overrides commonly live under `/etc/systemd/system/`.

Reload unit files:

```bash
sudo systemctl daemon-reload
```

Display a unit file:

```bash
systemctl cat sshd.service
```

Display unit properties:

```bash
systemctl show sshd.service
```

---

# 54. SYSTEMD SOCKETS

A socket unit allows systemd to monitor a network or local socket and activate a corresponding service when needed.

List sockets:

```bash
systemctl list-sockets
```

Check a socket:

```bash
systemctl status example.socket
```

Start a socket:

```bash
sudo systemctl start example.socket
```

Enable:

```bash
sudo systemctl enable example.socket
```

---

# 55. SYSTEMD TIMERS

Systemd timers schedule tasks.

List timers:

```bash
systemctl list-timers
```

List all timers:

```bash
systemctl list-timers --all
```

Inspect a timer:

```bash
systemctl status example.timer
```

Display timer configuration:

```bash
systemctl cat example.timer
```

Timers can replace cron jobs in many situations.

---

# 56. SERVICE DEPENDENCIES

Systemd supports dependencies between services.

Common directives:

| Directive | Purpose |
|---|---|
| Requires= | Requires another unit |
| Wants= | Weak dependency |
| After= | Starts after another unit |
| Before= | Starts before another unit |
| Conflicts= | Defines conflicting units |
| WantedBy= | Installation relationship |
| RequiredBy= | Reverse dependency |

Example:

```ini
[Unit]
Description=My Application
After=network.target
Wants=network-online.target

[Service]
ExecStart=/usr/bin/myapplication
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Save as:

```text
/etc/systemd/system/myapplication.service
```

Apply:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapplication.service
```

---

# PART 9: LOGGING AND MONITORING

# 57. JOURNALD

Systemd-journald collects system logs.

Ubuntu and Red Hat both use journald.

Check journal service:

```bash
systemctl status systemd-journald
```

Logs may be stored persistently or temporarily depending on configuration.

Main configuration:

```text
/etc/systemd/journald.conf
```

Inspect:

```bash
sudo nano /etc/systemd/journald.conf
```

Important settings:

```ini
Storage=persistent
SystemMaxUse=500M
RuntimeMaxUse=100M
```

Create persistent journal directory if needed:

```bash
sudo mkdir -p /var/log/journal
```

Restart:

```bash
sudo systemctl restart systemd-journald
```

---

# 58. JOURNALCTL

Display all logs:

```bash
journalctl
```

Display logs from the current boot:

```bash
journalctl -b
```

Display logs from the previous boot:

```bash
journalctl -b -1
```

Follow logs:

```bash
journalctl -f
```

Display logs for a service:

```bash
journalctl -u sshd
```

Display the last 50 lines:

```bash
journalctl -n 50
```

Display logs since a particular time:

```bash
journalctl --since "1 hour ago"
```

Display logs for a specific priority:

```bash
journalctl -p err
```

Common priorities:

| Priority | Meaning |
|---|---|
| 0 | Emergency |
| 1 | Alert |
| 2 | Critical |
| 3 | Error |
| 4 | Warning |
| 5 | Notice |
| 6 | Informational |
| 7 | Debug |

---

# 59. RSYSLOG

Rsyslog is a system logging service.

It can collect, process and forward logs.

Install:

```bash
sudo dnf install rsyslog
```

Start:

```bash
sudo systemctl enable --now rsyslog
```

Main configuration:

```text
/etc/rsyslog.conf
```

Additional configuration:

```text
/etc/rsyslog.d/
```

Check status:

```bash
systemctl status rsyslog
```

View logs:

```bash
sudo tail -f /var/log/messages
```

Authentication logs may be found in:

```text
/var/log/secure
```

System messages commonly appear in:

```text
/var/log/messages
```

Important:

The exact log destinations depend on the rsyslog configuration and distribution.

---

# 60. LOG ROTATION

Logrotate manages log file rotation.

It prevents log files from growing indefinitely.

Install:

```bash
sudo dnf install logrotate
```

Main configuration:

```text
/etc/logrotate.conf
```

Additional configurations:

```text
/etc/logrotate.d/
```

Inspect:

```bash
sudo nano /etc/logrotate.conf
```

Test a configuration:

```bash
sudo logrotate -d /etc/logrotate.conf
```

Force rotation:

```bash
sudo logrotate -f /etc/logrotate.conf
```

Display logrotate timer or cron scheduling:

```bash
systemctl list-timers
```

---

# 61. PROCESS MANAGEMENT

These commands work similarly on Ubuntu and Red Hat.

Display processes:

```bash
ps aux
```

Display processes in tree form:

```bash
pstree
```

Monitor processes:

```bash
top
```

Install htop:

```bash
sudo dnf install htop
```

Run:

```bash
htop
```

Find a process:

```bash
pgrep nginx
```

Terminate a process:

```bash
kill PID
```

Force termination:

```bash
kill -9 PID
```

Find a process using a port:

```bash
sudo ss -tulnp
```

---

# PART 10: BOOT AND SYSTEM RECOVERY

# 62. BIOS AND UEFI

Both Ubuntu and Red Hat support BIOS and UEFI booting.

Check boot mode:

```bash
[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS
```

UEFI uses an EFI System Partition (ESP).

BIOS systems commonly use a BIOS boot process involving GRUB.

---

# 63. GRUB2

GRUB2 is the bootloader commonly used on Red Hat systems.

Ubuntu also uses GRUB.

Display GRUB configuration:

```text
/etc/default/grub
```

Inspect:

```bash
sudo nano /etc/default/grub
```

On RHEL systems, generated GRUB configuration locations differ depending on BIOS or UEFI.

Common locations:

BIOS:

```text
/boot/grub2/grub.cfg
```

UEFI:

```text
/boot/efi/EFI/redhat/grub.cfg
```

The exact UEFI vendor directory may differ on Rocky Linux, AlmaLinux and Fedora.

Generate GRUB configuration on BIOS:

```bash
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
```

On modern UEFI systems, follow the distribution's documented GRUB regeneration procedure rather than blindly overwriting a vendor-specific GRUB stub.

Ubuntu comparison:

```bash
sudo update-grub
```

---

# 64. KERNEL MANAGEMENT

Display kernel version:

```bash
uname -r
```

Display installed kernels:

```bash
rpm -q kernel
```

List kernel packages:

```bash
dnf list installed kernel
```

Install kernel updates:

```bash
sudo dnf upgrade kernel
```

Display kernel modules:

```bash
lsmod
```

Display kernel information:

```bash
uname -a
```

RHEL generally retains multiple installed kernel versions to support recovery.

Do not remove the currently running kernel.

---

# 65. INITRAMFS AND DRACUT

Ubuntu commonly uses:

```bash
update-initramfs
```

Red Hat commonly uses:

```bash
dracut
```

Dracut generates the initial RAM filesystem used during boot.

Display available initramfs images:

```bash
ls -lh /boot/initramfs-*.img
```

Regenerate initramfs:

```bash
sudo dracut --force
```

Generate for a specific kernel:

```bash
sudo dracut --force /boot/initramfs-$(uname -r).img $(uname -r)
```

Inspect initramfs contents:

```bash
lsinitrd /boot/initramfs-$(uname -r).img
```

Important:

Do not regenerate or replace initramfs images unnecessarily. Incorrect boot configuration can make the system unbootable.

---

# 66. EMERGENCY AND RESCUE MODES

Display available targets:

```bash
systemctl list-units --type=target
```

Switch to rescue mode:

```bash
sudo systemctl rescue
```

Switch to emergency mode:

```bash
sudo systemctl emergency
```

These modes are used for system recovery and troubleshooting.

Emergency mode provides a more minimal environment than rescue mode.

---

# PART 11: AUTOMATION AND SCHEDULING

# 67. CRON

Cron is used to schedule recurring tasks.

It works on Ubuntu and Red Hat.

Install cron implementation on Red Hat:

```bash
sudo dnf install cronie
```

Start:

```bash
sudo systemctl enable --now crond
```

Ubuntu commonly uses the service name:

```text
cron
```

Red Hat commonly uses:

```text
crond
```

Check:

```bash
systemctl status crond
```

---

# 68. CRONTAB

Edit current user's scheduled jobs:

```bash
crontab -e
```

Display:

```bash
crontab -l
```

Remove all current user's cron jobs:

```bash
crontab -r
```

Example:

```cron
0 2 * * * /usr/local/bin/backup.sh
```

This runs the backup script every day at 2 AM.

System cron directories:

```text
/etc/cron.hourly/
/etc/cron.daily/
/etc/cron.weekly/
/etc/cron.monthly/
```

Main system cron configuration:

```text
/etc/crontab
```

---

# 69. AT COMMAND

The `at` command schedules a one-time task.

Install:

```bash
sudo dnf install at
```

Start the service:

```bash
sudo systemctl enable --now atd
```

Schedule a task:

```bash
at 10:00
```

Enter the command:

```bash
touch /tmp/example.txt
```

Finish with:

```text
Ctrl+D
```

List scheduled tasks:

```bash
atq
```

Remove a scheduled task:

```bash
atrm JOB_ID
```

---

# PART 12: ADVANCED ADMINISTRATION

# 70. KERNEL MODULES

Kernel modules extend Linux kernel functionality.

Display loaded modules:

```bash
lsmod
```

Display information about a module:

```bash
modinfo module_name
```

Load a module:

```bash
sudo modprobe module_name
```

Remove a module:

```bash
sudo modprobe -r module_name
```

List available modules:

```bash
find /lib/modules/$(uname -r) -type f
```

Important configuration:

```text
/etc/modprobe.d/
```

---

# 71. DEVICE MANAGEMENT AND UDEV

Udev manages device events and device nodes.

It reacts when hardware devices are connected or disconnected.

Inspect devices:

```bash
lsblk
```

Display device information:

```bash
udevadm info --query=all --name=/dev/sda
```

Monitor device events:

```bash
sudo udevadm monitor
```

Reload udev rules:

```bash
sudo udevadm control --reload
```

Trigger device events:

```bash
sudo udevadm trigger
```

Udev rules are commonly stored in:

```text
/etc/udev/rules.d/
```

Vendor rules:

```text
/usr/lib/udev/rules.d/
```

---

# 72. NFS

NFS means Network File System.

It allows a Linux computer to access files stored on another network computer.

Install NFS utilities on a Red Hat client:

```bash
sudo dnf install nfs-utils
```

Start NFS-related services as needed:

```bash
sudo systemctl enable --now nfs-client.target
```

Display NFS exports:

```bash
showmount -e 192.168.1.10
```

Create mount point:

```bash
sudo mkdir -p /mnt/shared
```

Mount:

```bash
sudo mount -t nfs 192.168.1.10:/shared /mnt/shared
```

Persistent configuration:

```text
/etc/fstab
```

Example:

```text
192.168.1.10:/shared /mnt/shared nfs defaults,_netdev 0 0
```

Server-side NFS configuration commonly uses:

```text
/etc/exports
```

Example:

```text
/shared 192.168.1.0/24(rw,sync,root_squash)
```

Apply exports:

```bash
sudo exportfs -rav
```

---

# 73. SAMBA

Samba provides SMB/CIFS file and printer sharing.

Install:

```bash
sudo dnf install samba samba-client samba-common
```

Main configuration:

```text
/etc/samba/smb.conf
```

Inspect:

```bash
sudo nano /etc/samba/smb.conf
```

Test configuration:

```bash
testparm
```

Start services:

```bash
sudo systemctl enable --now smb nmb
```

The `nmb` service is relevant to NetBIOS name service and is not required in every modern Samba deployment.

Allow Samba through firewalld:

```bash
sudo firewall-cmd --permanent --add-service=samba
sudo firewall-cmd --reload
```

Create Samba user:

```bash
sudo smbpasswd -a charles
```

List shares:

```bash
smbclient -L localhost -U charles
```

SELinux also needs to be configured correctly for Samba shared directories.

---

# 74. PODMAN AND CONTAINERS

Red Hat commonly uses Podman for container management.

Podman is an alternative to Docker.

Install:

```bash
sudo dnf install podman
```

Check version:

```bash
podman --version
```

Pull image:

```bash
podman pull nginx
```

List images:

```bash
podman images
```

Run container:

```bash
podman run -d --name webserver -p 8080:80 nginx
```

List containers:

```bash
podman ps
```

Display all containers:

```bash
podman ps -a
```

Stop:

```bash
podman stop webserver
```

Remove:

```bash
podman rm webserver
```

Display logs:

```bash
podman logs webserver
```

Podman supports rootless containers, allowing ordinary users to run containers without full root privileges.

---

# 75. SYSTEM PERFORMANCE MONITORING

Important tools:

Install monitoring utilities:

```bash
sudo dnf install sysstat
```

Display memory:

```bash
free -h
```

Display CPU and processes:

```bash
top
```

Display disk usage:

```bash
df -h
```

Display disk activity:

```bash
iostat
```

Display memory statistics:

```bash
vmstat
```

Display load average:

```bash
uptime
```

Display open files:

```bash
lsof
```

Display network statistics:

```bash
ss -s
```

---

# 76. SYSTEM HARDENING

System hardening means reducing the attack surface of a Linux system.

Important practices:

1. Remove unnecessary packages.
2. Disable unused services.
3. Use strong authentication.
4. Restrict SSH access.
5. Keep packages updated.
6. Enable SELinux.
7. Configure firewalld.
8. Use trusted repositories.
9. Verify package signatures.
10. Monitor authentication logs.
11. Configure password policies.
12. Protect system configuration files.
13. Use appropriate filesystem permissions.
14. Configure automatic security updates.
15. Maintain backups.

Check enabled services:

```bash
systemctl list-unit-files --state=enabled
```

Check running services:

```bash
systemctl list-units --type=service --state=running
```

Check listening ports:

```bash
sudo ss -tulnp
```

Check SELinux:

```bash
getenforce
```

Check firewall:

```bash
sudo firewall-cmd --state
```

Check updates:

```bash
sudo dnf check-update
```

---

# 77. COMPLETE UBUNTU-TO-RED HAT COMMAND COMPARISON

| Task | Ubuntu | Red Hat |
|---|---|---|
| Update metadata | apt update | dnf makecache |
| Upgrade packages | apt upgrade | dnf upgrade |
| Install package | apt install | dnf install |
| Remove package | apt remove | dnf remove |
| List installed packages | dpkg -l | rpm -qa |
| Package information | apt show | dnf info |
| List package files | dpkg -L | rpm -ql |
| Find package owner | dpkg -S | rpm -qf |
| Verify package | dpkg -V | rpm -V |
| Verify RPM file | N/A | rpm -K |
| Search package | apt search | dnf search |
| Repository list | apt policy | dnf repolist |
| User creation | adduser | useradd |
| User deletion | deluser | userdel |
| Group creation | addgroup | groupadd |
| Add user to group | usermod -aG | usermod -aG |
| Administrative group | sudo | wheel |
| PAM | PAM | PAM + authselect |
| Firewall | UFW | firewalld |
| Firewall command | ufw | firewall-cmd |
| Firewall backend | nftables or iptables | nftables commonly |
| MAC security | AppArmor commonly | SELinux commonly |
| MAC status | aa-status | getenforce |
| Network management | Netplan commonly | NetworkManager |
| Network CLI | netplan / nmcli | nmcli |
| SSH server package | openssh-server | openssh-server |
| SSH service | ssh | sshd |
| Automatic updates | unattended-upgrades | dnf-automatic |
| Initramfs | update-initramfs | dracut |
| GRUB generation | update-grub | grub2-mkconfig |
| System logs | journalctl | journalctl |
| System logging | rsyslog | rsyslog |
| Cron service | cron | crond |
| NFS package | nfs-common | nfs-utils |
| Samba package | samba | samba |
| Container engine | Docker/Podman | Podman commonly |
| Disk management | LVM | LVM |
| Default filesystem | ext4 commonly | XFS commonly |
| Mount configuration | /etc/fstab | /etc/fstab |
| Network configuration | Netplan YAML | NetworkManager profiles |
| Cryptographic policy | Application-specific configuration and supported system policies | update-crypto-policies |

---

# 78. IMPORTANT RED HAT CONFIGURATION FILES

| File or directory | Purpose |
|---|---|
| `/etc/os-release` | Distribution identification |
| `/etc/redhat-release` | Release identification |
| `/etc/dnf/dnf.conf` | DNF configuration |
| `/etc/yum.repos.d/` | Repository configuration |
| `/etc/rpm/` | RPM-related configuration |
| `/etc/passwd` | User accounts |
| `/etc/shadow` | Password information |
| `/etc/group` | Group information |
| `/etc/gshadow` | Secure group information |
| `/etc/sudoers` | Sudo configuration |
| `/etc/sudoers.d/` | Additional sudo configuration |
| `/etc/pam.d/` | PAM service configurations |
| `/etc/authselect/` | Authselect profiles |
| `/etc/security/` | Security-related configuration |
| `/etc/selinux/config` | SELinux configuration |
| `/etc/ssh/sshd_config` | SSH server configuration |
| `/etc/firewalld/` | Firewalld configuration |
| `/etc/sysconfig/` | Various system configuration |
| `/etc/fstab` | Persistent filesystem mounts |
| `/etc/hostname` | Hostname configuration |
| `/etc/hosts` | Static hostname mapping |
| `/etc/resolv.conf` | DNS resolver configuration |
| `/etc/NetworkManager/` | NetworkManager configuration |
| `/etc/systemd/system/` | Administrator systemd units and overrides |
| `/usr/lib/systemd/system/` | Vendor systemd units |
| `/etc/cron.d/` | System cron jobs |
| `/etc/cron.daily/` | Daily scheduled scripts |
| `/etc/rsyslog.conf` | Rsyslog configuration |
| `/etc/logrotate.conf` | Log rotation configuration |
| `/etc/crypto-policies/` | System cryptographic policy configuration |
| `/boot/` | Kernel and boot files |
| `/var/log/` | Log files |

---

# 79. IMPORTANT RED HAT ADMINISTRATION COMMANDS

## Package management

```bash
dnf install
dnf remove
dnf upgrade
dnf update
dnf search
dnf info
dnf repolist
dnf history
rpm -qa
rpm -qi
rpm -ql
rpm -qf
rpm -V
rpm -K
```

## User management

```bash
useradd
usermod
userdel
groupadd
groupdel
passwd
chage
id
groups
getent
```

## Authentication

```bash
authselect current
authselect list
authselect check
visudo
faillock
```

## Security

```bash
getenforce
sestatus
setenforce
restorecon
semanage
getsebool
setsebool
update-crypto-policies
```

## Network

```bash
nmcli
ip
ss
ping
dig
hostnamectl
ip route
```

## Firewall

```bash
firewall-cmd
systemctl status firewalld
nft list ruleset
```

## Storage

```bash
lsblk
blkid
df
du
mount
umount
fdisk
parted
pvs
vgs
lvs
mkfs.xfs
xfs_growfs
xfs_repair
```

## Services and logs

```bash
systemctl
journalctl
rsyslog
logrotate
```

## Boot and kernel

```bash
uname
grub2-mkconfig
dracut
lsmod
modprobe
```

---

# 80. RECOMMENDED LEARNING ORDER

Since you already know Linux and Ubuntu, follow this order when learning Red Hat.

| Stage | Topic | Main tools |
|---|---|---|
| 1 | Red Hat architecture | os-release, hostnamectl |
| 2 | Package management | RPM, DNF |
| 3 | Repository management | DNF, repo files, GPG |
| 4 | User administration | useradd, usermod, groupadd |
| 5 | Authentication | PAM, authselect, wheel |
| 6 | File systems | XFS, LVM, fstab |
| 7 | Permissions | chmod, ACL, umask |
| 8 | Mandatory access control | SELinux |
| 9 | Networking | NetworkManager, nmcli |
| 10 | Firewall | firewalld, firewall-cmd |
| 11 | System services | systemd, systemctl |
| 12 | Logging | journald, journalctl, rsyslog |
| 13 | Boot management | GRUB2, dracut |
| 14 | Automation | cron, systemd timers |
| 15 | Advanced administration | Podman, NFS, Samba, Ansible |

---

# 81. FINAL UNDERSTANDING

The most important thing to understand is that Red Hat is not a completely different operating system from Ubuntu.

Both distributions use:

- Linux kernel.
- GNU utilities.
- systemd.
- Linux filesystem hierarchy.
- Users and groups.
- POSIX permissions.
- PAM.
- TCP/IP networking.
- LVM.
- cron.
- SSH.
- journald.
- Linux device management.

The major differences are often the administration tools and default configurations.

For example:

**Package management:**

Ubuntu uses APT and dpkg.

Red Hat uses DNF and RPM.

**Firewall management:**

Ubuntu commonly uses UFW.

Red Hat commonly uses firewalld.

**Mandatory access control:**

Ubuntu commonly uses AppArmor.

Red Hat commonly uses SELinux.

**Network management:**

Ubuntu commonly uses Netplan.

Red Hat commonly uses NetworkManager and nmcli.

**Authentication management:**

Both use PAM, but Red Hat commonly uses authselect to manage PAM configurations.

**Filesystem:**

Ubuntu commonly uses ext4.

Red Hat commonly uses XFS.

**Automatic updates:**

Ubuntu commonly uses unattended-upgrades.

Red Hat can use dnf-automatic.

**Boot management:**

Ubuntu uses GRUB and update-initramfs.

Red Hat uses GRUB2 and dracut.

Once you understand these corresponding tools, you can administer both Ubuntu and Red Hat-based Linux systems without having to relearn Linux fundamentals.

**END OF DOCUMENT**
