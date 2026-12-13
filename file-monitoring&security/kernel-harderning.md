# Red Hat Linux: Kernel Hardening, sysctl, GRUB and Boot Security

## Table of Contents

1. Introduction to Kernel Hardening
2. Understanding the Linux Kernel
3. Understanding sysctl
4. Creating Your Own Configuration in `/etc/sysctl.d/`
5. Important Kernel Security Parameters
6. Network Kernel Hardening
   - IP Forwarding
   - ICMP Redirects
   - TCP SYN Cookies
   - Reverse Path Filtering
   - Source Routing
   - Martian Packet Logging
7. Memory and Process Security
   - ASLR
   - Kernel Pointer Restriction
   - Kernel Log Restriction
   - Process Tracing
8. Creating a Complete sysctl Security Configuration
9. Understanding Kernel Modules
10. Managing Modules with modprobe
11. Understanding `/etc/modprobe.d/`
12. Blocking Kernel Modules
13. Understanding initramfs and dracut
14. Understanding the Linux Boot Process
15. Understanding GRUB
16. Protecting GRUB with a Password
17. Recovering a Forgotten Root Password
   - Understanding `init=`
   - Understanding `rd.break`
   - Using chroot
   - SELinux Relabelling
18. Disabling Ctrl + Alt + Delete
19. Additional Kernel Hardening Techniques
20. Understanding Secure Boot and Disk Encryption
21. Kernel Hardening on Red Hat WSL
22. Important Commands and Configuration Paths
23. Practical Exercises

---

# 1. Introduction to Kernel Hardening

Before learning sysctl, GRUB passwords, kernel modules and boot security, we need to understand kernel hardening.

The Linux kernel is the core component of the operating system.

It manages:

- Memory and CPU resources.
- Processes and process scheduling.
- File systems and storage.
- Network communication.
- Hardware and device drivers.
- Access to system resources.

The kernel operates with high privileges. If an attacker successfully exploits the kernel, the entire operating system may be compromised.

### What is kernel hardening?

Kernel hardening means configuring and restricting the Linux kernel to reduce the attack surface and prevent unauthorised access to sensitive system functionality.

### Why is kernel hardening important?

| Security problem | Hardening objective |
|---|---|
| Network attacks | Restrict unnecessary network behaviour |
| Kernel vulnerabilities | Reduce exposed kernel functionality |
| Privilege escalation | Restrict dangerous kernel features |
| Unauthorised boot changes | Protect the boot process |
| Malicious kernel modules | Restrict module loading |
| Memory attacks | Enable memory protection mechanisms |
| IP forwarding abuse | Prevent unwanted packet routing |
| Unauthorised system access | Restrict recovery and emergency access |

Kernel hardening does not make a system impossible to compromise. It reduces the attack surface and limits the impact of attacks.

---

# 2. Understanding the Linux Kernel

The Linux kernel is responsible for communication between software and hardware.

For example:

When an application wants to read a file, it requests the kernel to access the file system and storage device.

When an application wants to communicate over a network, it uses kernel networking functionality.

The kernel provides:

1. Process management.
2. Memory management.
3. Device management.
4. File system management.
5. Networking.
6. Security and access control.

### Important kernel-related locations

| Location | Purpose |
|---|---|
| `/boot/` | Contains boot-related files, including kernel and initramfs images |
| `/lib/modules/` | Contains kernel modules for installed kernel versions |
| `/proc/sys/` | Exposes many adjustable kernel parameters |
| `/etc/sysctl.conf` | Traditional persistent sysctl configuration file |
| `/etc/sysctl.d/` | Administrator-managed persistent sysctl configuration |
| `/usr/lib/sysctl.d/` | Distribution and package-provided sysctl configuration |
| `/run/sysctl.d/` | Runtime sysctl configuration |
| `/etc/modprobe.d/` | Administrator-managed kernel module configuration |
| `/usr/lib/modprobe.d/` | Distribution or package-provided module configuration |
| `/etc/modules-load.d/` | Configuration for modules to load during boot |

---

# 3. Understanding sysctl

`sysctl` is a Linux utility used to view and modify kernel parameters while the system is running.

Kernel parameters control how the kernel behaves.

Examples include:

- Enabling or disabling IP forwarding.
- Controlling ICMP redirects.
- Enabling TCP SYN cookies.
- Configuring IP address randomisation.
- Restricting access to kernel logs.
- Controlling reverse path filtering.

## 3.1 View kernel parameters

```bash
sysctl -a
```

This displays available kernel parameters.

To inspect one parameter:

```bash
sysctl net.ipv4.ip_forward
```

Example:

```text
net.ipv4.ip_forward = 0
```

This means IPv4 forwarding is disabled.

You can also read the value directly:

```bash
cat /proc/sys/net/ipv4/ip_forward
```

The `/proc/sys/` directory exposes many kernel parameters as files.

## 3.2 Temporarily change a kernel parameter

Example:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Meaning:

- `sudo`: execute with administrative privileges.
- `sysctl`: manage kernel parameters.
- `-w`: write a new value.
- `net.ipv4.ip_forward`: parameter being changed.
- `1`: enable the parameter.

This change takes effect immediately but is not necessarily permanent after reboot.

Disable it:

```bash
sudo sysctl -w net.ipv4.ip_forward=0
```

## 3.3 Difference between temporary and permanent settings

| Method | Purpose | Persistence |
|---|---|---|
| `sysctl -w` | Changes a parameter immediately | Usually lost after reboot |
| `/etc/sysctl.conf` | Stores persistent settings | Persistent |
| `/etc/sysctl.d/*.conf` | Stores separate persistent settings | Persistent |
| `/proc/sys/` | Exposes live kernel parameters | Usually temporary |

---

# 4. Creating Your Own Configuration in `/etc/sysctl.d/`

You should avoid modifying vendor configuration files in `/usr/lib/sysctl.d/` unnecessarily.

Instead, create your own configuration in:

```text
/etc/sysctl.d/
```

This makes your changes easier to manage.

## 4.1 Understanding sysctl configuration directories

| Directory or file | Purpose |
|---|---|
| `/etc/sysctl.conf` | Traditional main configuration file |
| `/etc/sysctl.d/` | Administrator's configuration files |
| `/usr/lib/sysctl.d/` | Vendor and package configurations |
| `/run/sysctl.d/` | Runtime configurations |

Files in these directories are processed according to systemd-sysctl configuration rules. Files with the same name in higher-priority directories can override lower-priority copies. Settings within the resulting configuration are also processed in lexical order.

## 4.2 Create your own configuration

Create a file:

```bash
sudo nano /etc/sysctl.d/90-local-security.conf
```

Why use `90`?

It helps identify your local security configuration and generally places it after many vendor configuration files.

However, a later file can still override your settings.

## 4.3 Understanding the configuration format

A sysctl configuration uses this format:

```text
parameter_name = value
```

Example:

```text
net.ipv4.ip_forward = 0
```

Meaning:

- `net`: network-related kernel settings.
- `ipv4`: IPv4 protocol.
- `ip_forward`: controls packet forwarding.
- `0`: disable forwarding.

Comments begin with `#`.

Example:

```text
# Disable IPv4 forwarding
net.ipv4.ip_forward = 0
```

The comment explains the purpose of the setting. It is not executed.

## 4.4 Apply your configuration

To load one configuration file:

```bash
sudo sysctl --load=/etc/sysctl.d/90-local-security.conf
```

To load the applicable system configuration files:

```bash
sudo sysctl --system
```

Verify:

```bash
sysctl net.ipv4.ip_forward
```

Important:

`sysctl --system` reloads the applicable configuration files. If a setting is defined more than once, a later processed definition may override an earlier one.

---

# 5. Important Kernel Security Parameters

Before building a security configuration, understand what each parameter does.

## 5.1 Network-related parameters

| Parameter | Purpose |
|---|---|
| `net.ipv4.ip_forward` | Controls IPv4 packet forwarding |
| `net.ipv4.conf.all.accept_redirects` | Controls acceptance of ICMP redirects |
| `net.ipv4.conf.default.accept_redirects` | Default ICMP redirect acceptance for new interfaces |
| `net.ipv4.conf.all.send_redirects` | Controls sending ICMP redirects |
| `net.ipv4.conf.default.send_redirects` | Default redirect-sending behaviour for new interfaces |
| `net.ipv4.tcp_syncookies` | Controls TCP SYN cookies |
| `net.ipv4.conf.all.rp_filter` | Controls reverse path filtering |
| `net.ipv4.conf.default.rp_filter` | Default reverse path filtering for new interfaces |
| `net.ipv4.conf.all.accept_source_route` | Controls acceptance of IPv4 source-routed packets |
| `net.ipv4.conf.default.accept_source_route` | Default source-route acceptance for new interfaces |
| `net.ipv4.conf.all.log_martians` | Controls logging of certain suspicious or invalid packets |

## 5.2 Kernel and memory-related parameters

| Parameter | Purpose |
|---|---|
| `kernel.randomize_va_space` | Controls address space randomisation |
| `kernel.kptr_restrict` | Restricts exposure of kernel pointer addresses |
| `kernel.dmesg_restrict` | Restricts access to kernel logs |
| `kernel.yama.ptrace_scope` | Restricts process tracing |

---

# 6. Network Kernel Hardening

## 6.1 IP forwarding

### What is IP forwarding?

IP forwarding allows a Linux machine to receive network packets on one interface and send them through another interface.

Imagine a Linux machine with two network interfaces:

```text
Network A
192.168.1.0/24
       |
       |
       v
+--------------------+
|    Linux Router    |
|                    |
| Interface 1        |
| Interface 2        |
+--------------------+
       |
       |
       v
Network B
192.168.2.0/24
```

A computer on Network A wants to communicate with a computer on Network B.

The Linux machine must forward the packet between its interfaces.

That is IP forwarding.

Check the current value:

```bash
sysctl net.ipv4.ip_forward
```

Values:

| Value | Meaning |
|---|---|
| `0` | Forwarding disabled |
| `1` | Forwarding enabled |

Enable:

```bash
sudo sysctl -w net.ipv4.ip_forward=1
```

Disable:

```bash
sudo sysctl -w net.ipv4.ip_forward=0
```

### Why does IP forwarding matter for security?

If a normal workstation does not need to act as a router, enabling forwarding unnecessarily may allow it to route traffic between networks.

This can increase the attack surface.

However, forwarding may be necessary when building:

- Linux routers.
- Firewalls.
- VPN gateways.
- Container networking environments.
- Kubernetes networking environments.

Do not disable forwarding on a machine that requires it.

Important: changing `ip_forward` can reset other IPv4 settings to host or router defaults. Review related network settings after changing it.

## 6.2 ICMP redirects

### What is ICMP?

ICMP means Internet Control Message Protocol.

It is used for network error reporting and diagnostic messages.

For example:

```bash
ping 8.8.8.8
```

Ping uses ICMP Echo Request and Echo Reply messages.

### What are ICMP redirects?

Imagine your computer sends traffic to a router.

That router knows another router is a better next hop for the destination.

It can send an ICMP Redirect message telling your computer to use the other router.

This may be useful in some network environments.

However, accepting fraudulent redirects can manipulate routing decisions.

Important parameters:

```text
net.ipv4.conf.all.accept_redirects
net.ipv4.conf.default.accept_redirects
```

| Parameter | Meaning |
|---|---|
| `accept_redirects` | Controls whether ICMP redirect messages are accepted |
| `all` | Controls the aggregate setting across interfaces |
| `default` | Supplies a default for interfaces created later |

Disable acceptance:

```bash
sudo sysctl -w net.ipv4.conf.all.accept_redirects=0
sudo sysctl -w net.ipv4.conf.default.accept_redirects=0
```

There is also:

```text
net.ipv4.conf.all.send_redirects
```

This controls whether the system sends ICMP redirect messages to other hosts.

A normal workstation that is not acting as a router generally does not need to send them.

Disable:

```bash
sudo sysctl -w net.ipv4.conf.all.send_redirects=0
sudo sysctl -w net.ipv4.conf.default.send_redirects=0
```

## 6.3 TCP SYN cookies

### Understanding the TCP three-way handshake

TCP uses a three-way handshake to establish a connection.

```text
CLIENT                         SERVER

   |                              |
   | -------- SYN --------------> |
   |                              |
   | <------- SYN-ACK ----------- |
   |                              |
   | -------- ACK --------------> |
   |                              |
   |       CONNECTION             |
   |       ESTABLISHED             |
```

### What is a SYN flood?

A SYN flood attack sends many TCP SYN requests but does not complete the handshakes.

The server may use resources maintaining incomplete connections.

### What are SYN cookies?

SYN cookies help protect a server when its SYN backlog overflows.

The server uses specially constructed sequence information to avoid allocating normal connection state for every incomplete request.

Check:

```bash
sysctl net.ipv4.tcp_syncookies
```

Enable:

```bash
sudo sysctl -w net.ipv4.tcp_syncookies=1
```

Values:

| Value | Meaning |
|---|---|
| `0` | Disabled |
| `1` | Enable SYN cookies as a fallback when the SYN backlog overflows |
| `2` | Send SYN cookies unconditionally, mainly for testing |

For normal server hardening, `1` is generally appropriate.

SYN cookies are not a replacement for proper firewall rules, server capacity planning or DDoS protection.

## 6.4 Reverse path filtering

Parameter:

```text
net.ipv4.conf.all.rp_filter
```

Reverse path filtering helps protect against IP source address spoofing.

Suppose a packet arrives claiming to come from:

```text
192.168.1.50
```

The kernel can check whether the routing table considers that source address reachable through the interface on which the packet arrived.

Values:

| Value | Meaning |
|---|---|
| `0` | Disabled |
| `1` | Strict reverse path checking |
| `2` | Loose reverse path checking |

Strict mode:

```bash
sudo sysctl -w net.ipv4.conf.all.rp_filter=1
sudo sysctl -w net.ipv4.conf.default.rp_filter=1
```

Strict mode is useful for straightforward network configurations.

Loose mode is often more appropriate where asymmetric routing is used.

Be careful with VPNs, multiple interfaces and asymmetric routing. Strict mode can reject legitimate packets.

## 6.5 Source routing

IP source routing allows the sender to influence the route taken by packets.

This is generally unnecessary on a normal workstation or server.

Parameter:

```text
net.ipv4.conf.all.accept_source_route
```

Disable:

```bash
sudo sysctl -w net.ipv4.conf.all.accept_source_route=0
sudo sysctl -w net.ipv4.conf.default.accept_source_route=0
```

This prevents the system from accepting IPv4 packets that use source routing.

## 6.6 Martian packet logging

Martian packets are packets with suspicious or invalid source or destination addresses according to the kernel's routing and networking checks.

Parameter:

```text
net.ipv4.conf.all.log_martians
```

Enable:

```bash
sudo sysctl -w net.ipv4.conf.all.log_martians=1
```

This enables logging of certain suspicious or invalid packets.

You can inspect kernel messages using:

```bash
sudo journalctl -k
```

Logging may produce additional messages, so monitor your logs.

---

# 7. Memory and Process Security

## 7.1 Address Space Layout Randomisation (ASLR)

ASLR means Address Space Layout Randomization.

It is a memory protection technique.

A running program uses memory addresses for:

- Stack.
- Heap.
- Libraries.
- Executable code.

If an attacker can predict important memory addresses, some memory exploitation techniques become easier.

ASLR makes memory locations less predictable by randomising their placement.

Check:

```bash
sysctl kernel.randomize_va_space
```

Values:

| Value | Meaning |
|---|---|
| `0` | Disable address space randomisation |
| `1` | Randomise selected memory regions |
| `2` | Randomise additional memory regions, including the heap |

Enable the normal stronger setting:

```bash
sudo sysctl -w kernel.randomize_va_space=2
```

ASLR is an important protection against certain memory-corruption attacks.

## 7.2 Restrict kernel pointer exposure

Kernel pointers are memory addresses used by the kernel.

Exposing these addresses can help attackers attempting certain memory exploitation techniques.

Parameter:

```text
kernel.kptr_restrict
```

Check:

```bash
sysctl kernel.kptr_restrict
```

Set:

```bash
sudo sysctl -w kernel.kptr_restrict=2
```

Value `2` applies a strict restriction to kernel pointer exposure.

## 7.3 Restrict access to kernel logs

Kernel logs can contain information about:

- Hardware.
- Drivers.
- Kernel operations.
- System errors.
- Kernel addresses.

Parameter:

```text
kernel.dmesg_restrict
```

Check:

```bash
sysctl kernel.dmesg_restrict
```

Set:

```bash
sudo sysctl -w kernel.dmesg_restrict=1
```

This restricts unprivileged access to kernel messages through `dmesg`.

## 7.4 Restrict process tracing

The `ptrace` system call allows one process to inspect or control another process.

Debuggers such as GDB use it.

However, unrestricted tracing can expose sensitive process information.

Parameter:

```text
kernel.yama.ptrace_scope
```

Check:

```bash
sysctl kernel.yama.ptrace_scope
```

Set:

```bash
sudo sysctl -w kernel.yama.ptrace_scope=1
```

This restricts which processes can be traced under the Yama Linux Security Module.

It may affect debugging tools and monitoring applications.

---

# 8. Creating Your Own Kernel Hardening Configuration

Now that you understand the parameters, you can combine them into one configuration file.

Create:

```bash
sudo nano /etc/sysctl.d/90-local-security.conf
```

Add:

```ini
# =================================================
# LOCAL LINUX KERNEL SECURITY CONFIGURATION
# File: /etc/sysctl.d/90-local-security.conf
# =================================================

# 1. Disable IPv4 forwarding on a normal host
net.ipv4.ip_forward = 0

# 2. Disable accepting ICMP redirects
net.ipv4.conf.all.accept_redirects = 0
net.ipv4.conf.default.accept_redirects = 0

# 3. Disable sending ICMP redirects
net.ipv4.conf.all.send_redirects = 0
net.ipv4.conf.default.send_redirects = 0

# 4. Ignore source-routed IPv4 packets
net.ipv4.conf.all.accept_source_route = 0
net.ipv4.conf.default.accept_source_route = 0

# 5. Enable TCP SYN cookies
net.ipv4.tcp_syncookies = 1

# 6. Enable strict reverse path filtering
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1

# 7. Enable IPv4 martian packet logging
net.ipv4.conf.all.log_martians = 1

# 8. Enable memory address randomisation
kernel.randomize_va_space = 2

# 9. Restrict kernel pointer exposure
kernel.kptr_restrict = 2

# 10. Restrict access to kernel logs
kernel.dmesg_restrict = 1

# 11. Restrict process tracing
kernel.yama.ptrace_scope = 1
```

### Important considerations

This is a starting profile for a normal Linux host, not a universal configuration for every server.

Before applying:

- Do not set `ip_forward=0` on a machine that must route traffic.
- Review reverse path filtering if you use VPNs or multiple network interfaces.
- Some parameters may be unavailable depending on the kernel version or configuration.
- Strict reverse path filtering can interfere with asymmetric routing.
- Restricting process tracing can affect debugging tools.

Apply:

```bash
sudo sysctl --load=/etc/sysctl.d/90-local-security.conf
```

Verify:

```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv4.tcp_syncookies
sysctl kernel.randomize_va_space
sysctl kernel.kptr_restrict
sysctl kernel.dmesg_restrict
sysctl kernel.yama.ptrace_scope
```

To inspect relevant supported settings:

```bash
sysctl -a 2>/dev/null | grep -E \
'ip_forward|accept_redirects|send_redirects|tcp_syncookies|rp_filter|randomize_va_space|kptr_restrict|dmesg_restrict'
```

### How to undo your configuration

Remove your own file:

```bash
sudo rm /etc/sysctl.d/90-local-security.conf
```

Reload the remaining configuration:

```bash
sudo sysctl --system
```

This restores settings from the remaining configuration files, not necessarily the original factory defaults.

---

# 9. Understanding Kernel Modules

A kernel module is a piece of code that can be loaded into the Linux kernel to provide additional functionality.

Instead of compiling every driver and feature directly into the kernel, Linux can load many modules when they are needed.

Examples:

- Network drivers.
- Storage drivers.
- Filesystem support.
- USB device drivers.
- Hardware drivers.
- Certain security features.

## 9.1 View loaded modules

```bash
lsmod
```

Example:

```text
Module                  Size  Used by
nf_conntrack           180224  2
xfs                    2048000  1
vfat                    24576  1
```

Understand the columns:

| Column | Meaning |
|---|---|
| Module | Name of the kernel module |
| Size | Memory size occupied by the module |
| Used by | Reference count and dependency information |

## 9.2 Get information about a module

```bash
modinfo xfs
```

This displays module information, such as:

- Filename.
- Description.
- Author.
- License.
- Version.
- Dependencies.
- Parameters.

## 9.3 Load a module

```bash
sudo modprobe MODULE_NAME
```

`modprobe` loads a module and handles its dependencies.

## 9.4 Remove a module

```bash
sudo modprobe -r MODULE_NAME
```

This attempts to remove a module that is not in use.

## 9.5 Find module files

```bash
find /lib/modules/"$(uname -r)" -type f
```

This searches module files belonging to the currently running kernel version.

## 9.6 Simulate module loading

```bash
modprobe -n -v MODULE_NAME
```

The `-n` option performs a dry run.

The `-v` option provides verbose output.

This helps you inspect what modprobe would do without actually loading the module.

---

# 10. Understanding `/etc/modprobe.d/`

This directory stores configuration files used by `modprobe`.

You can use it to:

- Prevent normal automatic loading of unwanted modules.
- Supply module parameters.
- Configure aliases.
- Define module dependencies.
- Control module installation and removal commands.

Important locations:

| Location | Purpose |
|---|---|
| `/etc/modprobe.d/` | Administrator-managed configuration |
| `/usr/lib/modprobe.d/` | Distribution and package-provided configuration |
| `/run/modprobe.d/` | Runtime configuration |

Prefer creating your own configuration in `/etc/modprobe.d/` rather than modifying vendor files.

## 10.1 Common modprobe directives

### `blacklist`

Example:

```text
blacklist example_module
```

This prevents the module's internal aliases from triggering automatic loading through normal alias-based resolution.

Important: `blacklist` alone does not guarantee that the module cannot be loaded explicitly.

### `install`

Example:

```text
install example_module /bin/false
```

This replaces the normal installation action with the specified command.

`/bin/false` exits unsuccessfully.

This is commonly used to refuse normal modprobe installation requests.

### `options`

Example:

```text
options example_module parameter=value
```

This passes a parameter to the module when it is loaded.

The actual parameter name and accepted value depend on the module.

### `alias`

Example:

```text
alias custom_device example_module
```

This associates an alias with a module.

### `softdep`

Example:

```text
softdep example_module pre: dependency_module
```

This declares a soft dependency.

It indicates that the dependency should be loaded before the specified module.

### `remove`

This defines a command to run when removing a module.

Example:

```text
remove example_module /sbin/modprobe -r example_module
```

Use custom removal commands carefully.

---

# 11. Blocking Kernel Modules

Suppose a machine does not need a particular module.

First, inspect it:

```bash
lsmod | grep example_module
```

Get its information:

```bash
modinfo example_module
```

Create your own configuration:

```bash
sudo nano /etc/modprobe.d/90-local-security.conf
```

Add:

```text
# Prevent normal automatic loading
blacklist example_module

# Refuse normal modprobe installation requests
install example_module /bin/false
```

Understand the lines:

- `blacklist`: excludes the module's aliases from normal automatic alias-based loading.
- `install`: replaces the normal installation action.
- `/bin/false`: returns failure rather than loading the module.

Check the simulated operation:

```bash
modprobe -n -v example_module
```

The output should show the configured refusal command.

### Important module-blocking limitations

This configuration is not a complete defence against a privileged administrator who can load modules through other mechanisms.

It does not automatically prevent:

- Direct module insertion through other tools.
- Loading of a module already built into the kernel.
- Every possible early-boot loading path.

For stronger module security, consider Secure Boot, module-signature enforcement and the kernel lockdown mechanisms supported by your platform.

Never blacklist essential storage, filesystem, network or boot modules without understanding their purpose.

---

# 12. Understanding initramfs and dracut

### What is initramfs?

Initramfs means initial RAM filesystem.

It is a temporary filesystem loaded into memory during the early stages of Linux boot.

It contains tools, scripts, drivers and other components needed to prepare the real root filesystem.

For example, the system may need storage drivers before it can access the disk containing the main operating system.

### What is dracut?

`dracut` is a tool used on Red Hat systems to create or rebuild initramfs images.

Check the installed version:

```bash
dracut --version
```

Rebuild the initramfs for the currently running kernel:

```bash
sudo dracut -f -v
```

Meaning:

- `dracut`: initramfs generation tool.
- `-f`: force replacement of an existing image.
- `-v`: verbose output.

You can also specify a kernel version and image:

```bash
sudo dracut -f /boot/initramfs-$(uname -r).img $(uname -r)
```

### Why is initramfs important for security?

It is part of the early boot environment.

A module may be included in initramfs and loaded before the normal root filesystem is available.

Therefore, module restrictions that must apply during early boot may require rebuilding initramfs.

Always back up important boot files and ensure you have a recovery method before modifying initramfs.

---

# 13. Understanding the Linux Boot Process

A simplified Linux boot process:

```text
1. BIOS / UEFI
       |
       v
2. GRUB Boot Loader
       |
       v
3. Linux Kernel
       |
       v
4. initramfs
       |
       v
5. Root Filesystem
       |
       v
6. systemd (PID 1)
       |
       v
7. System Services
       |
       v
8. Login
```

### 1. BIOS / UEFI

Initialises hardware and selects the boot device.

### 2. GRUB

Selects the operating system and kernel.

### 3. Linux kernel

Initialises hardware, memory management, networking and other kernel subsystems.

### 4. initramfs

Provides early userspace tools and prepares the actual root filesystem.

### 5. Root filesystem

The main Linux filesystem becomes available.

### 6. systemd

The normal init system starts and manages services and system startup.

### 7. System services

Services such as networking, logging and other background processes start.

### 8. Login

The system becomes ready for user interaction.

---

# 14. Understanding GRUB

GRUB means Grand Unified Bootloader.

It is responsible for loading the Linux kernel and initial RAM filesystem.

## 14.1 Why protect GRUB?

GRUB allows someone with physical access to interact with boot entries.

For example, someone may:

- Edit kernel boot parameters.
- Select another boot entry.
- Enter a recovery environment.
- Attempt to bypass normal authentication controls.

Protecting GRUB helps prevent unauthorised modifications to the boot process.

## 14.2 Important GRUB locations

| Location | Purpose |
|---|---|
| `/etc/default/grub` | Main administrator-managed GRUB settings |
| `/etc/grub.d/` | Scripts used to generate GRUB configuration |
| `/boot/grub2/grub.cfg` | Generated GRUB configuration, commonly used on RHEL 9 BIOS and UEFI installations |
| `/boot/efi/EFI/redhat/` | UEFI boot files and configuration references |
| `/boot/grub2/user.cfg` | GRUB user/password hash configuration, when generated by the Red Hat password tool |

Do not casually edit the generated `grub.cfg` file directly.

Use supported tools to generate configuration changes.

---

# 15. Protecting GRUB with a Password

Red Hat provides a command for setting a GRUB superuser password:

```bash
sudo grub2-setpassword
```

It prompts you to enter and confirm a password.

The command generates a protected GRUB configuration containing the password hash.

Inspect the generated file:

```bash
sudo cat /boot/grub2/user.cfg
```

Treat this file as sensitive.

### What does a GRUB password protect?

Depending on the generated configuration, it protects operations such as:

- Editing protected boot entries.
- Accessing protected GRUB commands.
- Changing boot parameters through protected menu operations.

### Important distinction

A GRUB password does not encrypt your disk.

It does not protect the contents of an unencrypted disk if someone can access that disk through another operating system or recovery environment.

For stronger boot security, consider:

- UEFI Secure Boot.
- Full-disk encryption.
- Firmware security.
- Physical security.
- Strong administrator passwords.

GRUB paths and procedures vary between RHEL releases and BIOS/UEFI installations. Follow the documentation for your installed release.

---

# 16. Recovering a Forgotten Root Password

This is an important Linux administration skill.

If you forget the root password, Red Hat provides a recovery procedure using the boot process.

Two parameters worth understanding are:

- `init=`
- `rd.break`

They do different things.

## 16.1 Understanding `init=`

Normally, after kernel initialisation, the kernel starts the first userspace process, usually systemd.

That process has PID 1.

Check it:

```bash
ps -p 1 -o pid,comm,args
```

The `init=` kernel parameter tells the kernel to start a specified executable as the initial userspace process instead of the normal init program.

Example:

```text
init=/bin/bash
```

This instructs the kernel to start Bash as PID 1.

It is a powerful boot-time override.

It may be useful in certain recovery scenarios, but it is not the preferred RHEL root-password recovery procedure.

The root filesystem may also be mounted read-only, and normal services may not be available.

## 16.2 Understanding `rd.break`

`rd.break` is a boot parameter used by the RHEL initramfs environment.

It stops the boot process in the early initramfs stage, before the normal root filesystem is handed over.

It is the documented approach commonly used for resetting a forgotten RHEL root password.

### Recovery procedure

1. Restart the machine.
2. Display the GRUB menu.
3. Select the kernel entry.
4. Press `e` to edit the boot entry.
5. Locate the line beginning with `linux`.
6. Append:

```text
rd.break
```

7. Press `Ctrl + X` to boot with the temporary changes.

You should reach an initramfs recovery shell.

## 16.3 Understand the `/sysroot` directory

During this recovery process, the installed system's root filesystem is normally mounted at:

```text
/sysroot
```

It is initially mounted read-only.

Remount it as read-write:

```bash
mount -o remount,rw /sysroot
```

Meaning:

- `mount`: manage mounted filesystems.
- `-o`: specify mount options.
- `remount`: change options on an existing mount.
- `rw`: read-write.
- `/sysroot`: the installed system's root filesystem.

## 16.4 Understanding chroot

Run:

```bash
chroot /sysroot
```

`chroot` means change root.

It changes the apparent root directory for the current process and its children.

You are now operating within the installed system's filesystem environment.

## 16.5 Reset the root password

Run:

```bash
passwd
```

Enter and confirm the new root password.

## 16.6 SELinux relabelling

SELinux uses security labels to control access to files and processes.

When resetting a password from a recovery environment, request a filesystem relabel during the next boot.

Run:

```bash
touch /.autorelabel
```

This creates a marker file that requests SELinux relabelling.

Exit the chroot:

```bash
exit
```

Exit the initramfs shell:

```bash
exit
```

The system continues booting and performs the relabelling.

Wait for the operation to finish.

### Important recovery notes

- This is for systems you own or are authorised to administer.
- A GRUB password alone does not prevent all physical-access recovery attacks.
- Full-disk encryption provides additional protection against offline access.
- Practise recovery in a disposable virtual machine before using it on an important system.

---

# 17. Disabling Ctrl + Alt + Delete

On many Linux systems, pressing:

```text
Ctrl + Alt + Delete
```

on the system console requests a reboot.

This behaviour is managed through systemd.

## 17.1 Understanding ctrl-alt-del.target

Systemd uses units to manage system operations.

A target is a special unit that groups other units or represents a system state or action.

The unit:

```text
ctrl-alt-del.target
```

represents the Ctrl + Alt + Delete action.

Inspect it:

```bash
systemctl status ctrl-alt-del.target
```

## 17.2 Understanding systemctl mask

Systemd provides different commands for managing units.

| Command | Meaning |
|---|---|
| `enable` | Configure automatic startup |
| `disable` | Remove automatic-start links |
| `start` | Start a unit now |
| `stop` | Stop a running unit |
| `mask` | Prevent a unit from being started, including through dependencies |
| `unmask` | Remove the mask |

Masking is stronger than disabling.

A masked unit is linked to `/dev/null`.

## 17.3 Disable Ctrl + Alt + Delete

Run:

```bash
sudo systemctl mask ctrl-alt-del.target
```

Check:

```bash
systemctl status ctrl-alt-del.target
```

The unit should show that it is masked.

## 17.4 Restore Ctrl + Alt + Delete

Run:

```bash
sudo systemctl unmask ctrl-alt-del.target
```

### What about repeated key presses?

Systemd also provides:

```text
CtrlAltDelBurstAction=
```

This controls the action taken when Ctrl + Alt + Delete is pressed repeatedly within a short period.

Inspect the system manager configuration:

```bash
systemd-analyze cat-config systemd/system.conf
```

This behaviour is separate from masking `ctrl-alt-del.target`.

---

# 18. Additional Kernel Hardening Techniques

Kernel hardening involves more than sysctl.

Other security features are important.

## 18.1 Secure Boot

Secure Boot is a UEFI firmware security feature.

It helps verify that boot components are signed by trusted keys.

Its purpose is to make it harder to load unauthorised boot components.

## 18.2 Kernel module signing

Kernel module signing helps ensure that modules loaded by the kernel have acceptable cryptographic signatures.

This is particularly important when enforcing module-signature policies.

## 18.3 Kernel lockdown

Kernel lockdown is a security mechanism that restricts certain operations that could undermine kernel integrity.

It may restrict activities such as:

- Access to sensitive kernel memory.
- Certain debugging operations.
- Certain direct hardware access mechanisms.
- Loading of unsigned modules, depending on policy and configuration.

Availability and enforcement depend on kernel configuration and platform support.

## 18.4 Keep the kernel updated

An outdated kernel may contain publicly known vulnerabilities.

Check for package updates:

```bash
sudo dnf check-update
```

Update packages:

```bash
sudo dnf upgrade
```

Check the running kernel:

```bash
uname -r
```

Kernel hardening cannot replace security patches.

---

# 19. Understanding Secure Boot and Disk Encryption

These technologies solve different security problems.

| Feature | Purpose |
|---|---|
| Secure Boot | Verifies trusted boot components |
| GRUB password | Restricts protected GRUB operations |
| Disk encryption | Protects stored data when the disk is offline |
| Kernel module signing | Controls which signed modules the kernel accepts |
| SELinux | Enforces mandatory access control policies |
| Kernel lockdown | Restricts certain operations that could compromise kernel integrity |

### Why is disk encryption important?

Suppose someone removes your hard drive and connects it to another computer.

If the disk is not encrypted, they may be able to access its contents without logging into your normal Linux installation.

Full-disk encryption, commonly implemented using LUKS on Linux, helps protect the stored data.

---

# 20. Kernel Hardening on Red Hat WSL

There is an important difference between a normal Red Hat installation and Red Hat running through WSL.

WSL uses a Microsoft-provided or configured Linux kernel.

Your Red Hat distribution runs as a WSL environment. It does not normally boot through its own independent GRUB-managed boot process.

| Feature | Normal RHEL installation | RHEL on WSL |
|---|---|---|
| `/etc/sysctl.d/` | Supported | Supported subject to WSL kernel support |
| `/etc/modprobe.d/` | Supported | Configuration exists, but module management is limited by the WSL host kernel |
| GRUB boot menu | Normally available | Not normally exposed |
| GRUB password | Supported | Not normally configurable from the distribution |
| `rd.break` recovery | Supported through GRUB | Normal GRUB recovery workflow unavailable |
| `init=` kernel argument | Can be configured at boot | Kernel command-line control is managed by WSL |
| systemd | Supported | Supported when enabled |
| Kernel module loading | Controlled by the installed kernel | Limited by the WSL kernel and host configuration |

### Check your running kernel

```bash
uname -r
```

### Check PID 1

```bash
ps -p 1 -o pid,comm,args
```

### Check systemd

```bash
systemctl is-system-running
```

### Check whether a parameter exists

```bash
sysctl kernel.randomize_va_space
```

If a setting is unavailable, the running kernel may not expose it.

### Important WSL note

You can practise:

- sysctl.
- Kernel parameter inspection.
- `/etc/sysctl.d/`.
- Module configuration concepts.
- systemd targets.
- Linux networking.
- Security configuration.

For complete GRUB password configuration, root-password recovery using `rd.break`, Secure Boot and early boot module management, use a full RHEL virtual machine.

---

# 21. Important Commands and Configuration Paths

## 21.1 sysctl commands

| Task | Command |
|---|---|
| Display kernel parameters | `sysctl -a` |
| Check a parameter | `sysctl parameter_name` |
| Temporarily change a parameter | `sysctl -w parameter=value` |
| Apply one configuration file | `sysctl --load=file` |
| Reload system configuration | `sysctl --system` |
| Read a kernel parameter directly | `cat /proc/sys/...` |

## 21.2 Kernel module commands

| Task | Command |
|---|---|
| View loaded modules | `lsmod` |
| Get module information | `modinfo module_name` |
| Load a module | `modprobe module_name` |
| Remove a module | `modprobe -r module_name` |
| Simulate module loading | `modprobe -n -v module_name` |
| Find module files | `find /lib/modules/$(uname -r) -type f` |

## 21.3 Boot and GRUB commands

| Task | Command |
|---|---|
| Check kernel version | `uname -r` |
| Set GRUB password | `grub2-setpassword` |
| Inspect GRUB user configuration | `sudo cat /boot/grub2/user.cfg` |
| Rebuild initramfs | `sudo dracut -f -v` |
| Inspect PID 1 | `ps -p 1 -o pid,comm,args` |

## 21.4 systemd commands

| Task | Command |
|---|---|
| Inspect Ctrl + Alt + Delete target | `systemctl status ctrl-alt-del.target` |
| Mask target | `sudo systemctl mask ctrl-alt-del.target` |
| Unmask target | `sudo systemctl unmask ctrl-alt-del.target` |
| Inspect system manager configuration | `systemd-analyze cat-config systemd/system.conf` |
| Check system state | `systemctl is-system-running` |

## 21.5 Important configuration paths

| Path | Purpose |
|---|---|
| `/etc/sysctl.conf` | Traditional persistent kernel settings |
| `/etc/sysctl.d/` | Your own persistent kernel configurations |
| `/usr/lib/sysctl.d/` | Vendor sysctl configurations |
| `/run/sysctl.d/` | Runtime sysctl configurations |
| `/proc/sys/` | Live kernel parameters |
| `/etc/modprobe.d/` | Your own module configurations |
| `/usr/lib/modprobe.d/` | Vendor module configurations |
| `/etc/modules-load.d/` | Modules to load during startup |
| `/lib/modules/` | Kernel module files |
| `/boot/` | Kernel and boot-related files |
| `/etc/default/grub` | Main GRUB settings |
| `/etc/grub.d/` | GRUB configuration-generation scripts |
| `/boot/grub2/` | GRUB configuration on RHEL |
| `/boot/efi/EFI/redhat/` | UEFI boot files |
| `/etc/systemd/system/` | Administrator-managed systemd unit configuration |

---

# 22. Practical Exercises

These exercises help you understand the concepts instead of just memorising commands.

## Exercise 1: sysctl

1. Display all kernel parameters.
2. Check `net.ipv4.ip_forward`.
3. Temporarily change its value in a suitable test environment.
4. Create `/etc/sysctl.d/90-local-security.conf`.
5. Add a kernel parameter.
6. Apply the configuration.
7. Verify the result.

## Exercise 2: Network hardening

Investigate:

```bash
sysctl net.ipv4.ip_forward
sysctl net.ipv4.tcp_syncookies
sysctl net.ipv4.conf.all.accept_redirects
sysctl net.ipv4.conf.all.rp_filter
```

Explain the purpose of each parameter.

## Exercise 3: Kernel modules

1. Run `lsmod`.
2. Inspect a module with `modinfo`.
3. Inspect the simulated loading operation with `modprobe -n -v`.
4. Examine `/etc/modprobe.d/`.
5. Explain the difference between `blacklist` and `install`.

Do not block essential modules on your working system.

## Exercise 4: systemd

1. Inspect `ctrl-alt-del.target`.
2. Mask it.
3. Verify that it is masked.
4. Unmask it.
5. Explain the difference between `disable` and `mask`.

## Exercise 5: Boot security

Study:

- BIOS and UEFI.
- GRUB.
- Kernel boot parameters.
- initramfs.
- `init=`.
- `rd.break`.
- `chroot`.
- SELinux relabelling.
- Secure Boot.
- Disk encryption.

Practise password recovery in a disposable virtual machine.

---

# 23. Final Revision: Important Concepts

| Concept | What you should remember |
|---|---|
| Kernel hardening | Reduces the kernel attack surface |
| sysctl | Views and changes kernel parameters |
| `/etc/sysctl.d/` | Stores your own persistent kernel settings |
| IP forwarding | Allows a Linux machine to route packets |
| ICMP redirects | Inform hosts about alternative routes |
| SYN cookies | Help protect against SYN backlog exhaustion |
| ASLR | Randomises memory addresses |
| `rp_filter` | Helps detect packets with suspicious source routing |
| `modprobe` | Loads and removes kernel modules |
| `/etc/modprobe.d/` | Stores module-loading configuration |
| `blacklist` | Prevents normal alias-based automatic module loading |
| `install` | Overrides the normal module installation action |
| initramfs | Provides early userspace during boot |
| dracut | Builds and updates initramfs images |
| GRUB | Loads the Linux kernel |
| GRUB password | Protects configured GRUB operations |
| `init=` | Overrides the initial userspace program |
| `rd.break` | Stops boot in the RHEL initramfs recovery environment |
| `chroot` | Changes the apparent root directory |
| `/.autorelabel` | Requests SELinux filesystem relabelling |
| systemd mask | Prevents a unit from being started normally |
| Secure Boot | Helps verify trusted boot components |
| LUKS | Provides Linux disk encryption |

---

# 24. Recommended Learning Order

For practical Linux administration and cybersecurity, study these topics in this order:

1. Understand the Linux kernel and its responsibilities.
2. Learn how `sysctl` works.
3. Learn to create your own files in `/etc/sysctl.d/`.
4. Study network security parameters.
5. Understand ASLR and other memory protections.
6. Learn kernel modules and `modprobe`.
7. Study `/etc/modprobe.d/`.
8. Understand initramfs and `dracut`.
9. Study the BIOS/UEFI and Linux boot sequence.
10. Learn GRUB configuration and password protection.
11. Practise root-password recovery in a virtual machine.
12. Understand systemd targets and masking.
13. Study Secure Boot, module signing and disk encryption.

**Final security principle:** Kernel hardening, boot security, module restrictions, SELinux, firewall rules, software updates and disk encryption work together. No single configuration provides complete Linux security.

**Useful manuals:**

```bash
man sysctl
man sysctl.d
man modprobe
man modprobe.d
man lsmod
man modinfo
man dracut
man grub2-setpassword
man systemd.special
man systemd.unit
man systemd-system.conf
```

Official documentation:
- Red Hat Enterprise Linux documentation: https://docs.redhat.com/
- Linux kernel documentation: https://docs.kernel.org/
- systemd documentation: https://www.freedesktop.org/software/systemd/man/
