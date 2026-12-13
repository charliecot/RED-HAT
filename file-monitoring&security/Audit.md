# Red Hat Linux: Audit System (auditd) Administration

## 1. What is auditd?

`auditd` means Linux Audit Daemon.

It is a background service that records security-related activities on a Linux system.

It helps administrators answer questions such as:

- Who modified `/etc/passwd`?
- Who changed the SSH configuration?
- When was a file deleted?
- Which user executed a particular command?
- When did someone change SELinux configuration?
- Which process attempted an operation that SELinux denied?

### Why is auditd important?

Auditd helps with:

1. Security monitoring.
2. Incident investigation.
3. Detecting unauthorised changes.
4. Tracking user activities.
5. Compliance and accountability.
6. Investigating suspicious system events.

### Example

Suppose someone modifies:

```text
/etc/ssh/sshd_config
```

An audit rule can record the event, including information such as the user identity, process, operation and time.

Auditd records events; it does not automatically prevent someone from changing the file.

---

## 2. Install auditd

On Red Hat:

```bash
sudo dnf install audit
```

The package provides the audit daemon and common audit utilities.

Check installation:

```bash
rpm -q audit
```

Check the service:

```bash
systemctl status auditd
```

Start it:

```bash
sudo systemctl start auditd
```

Enable it at boot:

```bash
sudo systemctl enable auditd
```

Check whether it is enabled:

```bash
systemctl is-enabled auditd
```

On RHEL, use the normal service-management commands for auditd. Some service operations may have restrictions because auditd is responsible for security event recording.

---

## 3. Important auditd paths

| Path | Purpose |
|---|---|
| `/etc/audit/auditd.conf` | Main audit daemon configuration |
| `/etc/audit/audit.rules` | Generated or directly used audit rules file |
| `/etc/audit/rules.d/` | Persistent rule files |
| `/var/log/audit/audit.log` | Main audit log |
| `/etc/audit/plugins.d/` | Audit plugin configuration |

### View the daemon configuration

```bash
sudo cat /etc/audit/auditd.conf
```

Some important settings include:

```ini
log_file = /var/log/audit/audit.log
log_format = ENRICHED
max_log_file = 8
num_logs = 5
space_left = 75
admin_space_left = 50
```

These are example values, not a universal recommended configuration.

| Setting | Meaning |
|---|---|
| `log_file` | Where audit events are written |
| `log_format` | Format used for audit records |
| `max_log_file` | Maximum size of an audit log file, in MB |
| `num_logs` | Number of rotated log files to retain |
| `space_left` | Disk-space threshold for a low-space warning |
| `admin_space_left` | Disk-space threshold for an administrator warning |

Do not blindly copy example values into production. Set log rotation and disk-space thresholds according to your storage capacity and retention requirements.

---

## 4. Understanding audit rules

Auditd uses rules to decide what events should be recorded.

For example, you can create a rule to monitor changes to:

```text
/etc/passwd
```

There are two main ways to add rules:

1. Temporarily using `auditctl`.
2. Persistently using files under `/etc/audit/rules.d/`.

---

## 5. auditctl

`auditctl` is used to control the audit system and add or remove audit rules.

Check the current rules:

```bash
sudo auditctl -l
```

Check audit status:

```bash
sudo auditctl -s
```

The status output includes information about the audit system, such as whether auditing is enabled and whether the kernel has recorded lost events.

### Add a temporary file monitoring rule

Suppose you want to monitor changes to:

```text
/etc/passwd
```

Run:

```bash
sudo auditctl -w /etc/passwd -p wa -k passwd_changes
```

Understand the options:

| Option | Meaning |
|---|---|
| `-w` | Watch a file or directory |
| `/etc/passwd` | The path to monitor |
| `-p` | Specify the operations to monitor |
| `wa` | Monitor write and attribute changes |
| `-k` | Assign a searchable key |
| `passwd_changes` | The rule's key name |

The rule monitors write activity and attribute changes.

Examples of attribute changes include changes to permissions, ownership and timestamps.

### Other permission letters

| Letter | Meaning |
|---|---|
| `r` | Read |
| `w` | Write |
| `x` | Execute |
| `a` | Attribute changes |

You can combine them.

For example:

```bash
sudo auditctl -w /etc/passwd -p rwa -k passwd_monitor
```

### Monitor a directory

```bash
sudo auditctl -w /etc/selinux/ -p wa -k selinux_changes
```

This monitors write and attribute changes in the directory tree.

**Note:** The `-w` watch syntax is supported on RHEL, but modern audit rule design often uses syscall-based rules with `-a` and `-F`. For very large or heavily used directories, design rules carefully to avoid unnecessary audit overhead.

---

## 6. Make audit rules persistent

A rule entered with `auditctl` is generally temporary. It may disappear after reboot.

To make a rule persistent, create a `.rules` file inside:

```text
/etc/audit/rules.d/
```

Example:

```bash
sudo vi /etc/audit/rules.d/security-monitor.rules
```

Add:

```text
-w /etc/passwd -p wa -k passwd_changes
-w /etc/shadow -p wa -k shadow_changes
-w /etc/group -p wa -k group_changes
-w /etc/selinux/ -p wa -k selinux_changes
```

Save the file.

Load the rules:

```bash
sudo augenrules --load
```

Check:

```bash
sudo auditctl -l
```

The `augenrules` utility combines the `.rules` files into the active audit rules configuration.

### List the rule files

```bash
ls -l /etc/audit/rules.d/
```

### View the generated rules

```bash
sudo cat /etc/audit/audit.rules
```

Do not edit the generated file directly when using `augenrules`. Make your changes in `/etc/audit/rules.d/` instead.

---

## 7. Monitor important security files

You can monitor files that control accounts, authentication and system security.

Example persistent rules:

```text
-w /etc/passwd -p wa -k account_changes
-w /etc/shadow -p wa -k password_changes
-w /etc/group -p wa -k group_changes
-w /etc/sudoers -p wa -k sudo_changes
-w /etc/sudoers.d/ -p wa -k sudo_changes
-w /etc/ssh/sshd_config -p wa -k ssh_config_changes
-w /etc/selinux/ -p wa -k selinux_changes
```

Place these rules in a file such as:

```text
/etc/audit/rules.d/security-monitor.rules
```

Load:

```bash
sudo augenrules --load
```

Verify:

```bash
sudo auditctl -l
```

These rules help identify modifications to important security configuration.

Remember that monitoring a directory may generate many events. Select rules according to what you actually need to investigate.

---

## 8. Monitor command execution

You can audit selected system calls associated with command execution.

For example, monitor executions of programs by users with an effective UID of zero.

For a 64-bit system:

```text
-a always,exit -F arch=b64 -S execve -F euid=0 -k root_command_execution
```

Understand it:

| Part | Meaning |
|---|---|
| `-a` | Add an audit rule |
| `always,exit` | Record the event when the system call exits |
| `-F arch=b64` | Apply to 64-bit system calls |
| `-S execve` | Monitor the `execve` system call |
| `-F euid=0` | Match processes with effective UID 0 |
| `-k` | Assign a searchable key |
| `root_command_execution` | The rule key |

This can produce a large number of events.

If you need to monitor 32-bit applications on a system that supports them, consider an appropriate `b32` rule too.

Put the rule in a persistent `.rules` file and load it using `augenrules --load`.

---

## 9. Search audit logs

The main audit log is:

```text
/var/log/audit/audit.log
```

View it:

```bash
sudo less /var/log/audit/audit.log
```

View the latest records:

```bash
sudo tail -f /var/log/audit/audit.log
```

Search for a particular key:

```bash
sudo ausearch -k passwd_changes
```

Search for recent events:

```bash
sudo ausearch -ts recent
```

Search for events from today:

```bash
sudo ausearch -ts today
```

Search for account-related events:

```bash
sudo ausearch -k account_changes
```

Interpret the output:

```bash
sudo ausearch -k passwd_changes -i
```

The `-i` option interprets certain numeric and hexadecimal values into human-readable forms.

### Search by user ID

```bash
sudo ausearch -ua 1000
```

This searches events associated with user ID 1000.

### Search by event type

```bash
sudo ausearch -m AVC
```

This searches for SELinux AVC event records.

### Search by time

```bash
sudo ausearch -ts 10:00:00
```

This searches from the specified time according to the command's time-range rules. Use `-te` to provide an end time when needed.

---

## 10. aureport

`aureport` creates summaries and reports from audit logs.

### General summary

```bash
sudo aureport
```

### Authentication report

```bash
sudo aureport -au
```

### Login report

```bash
sudo aureport -l
```

### Failed login report

```bash
sudo aureport -au --failed
```

### Executable report

```bash
sudo aureport -x
```

### File access report

```bash
sudo aureport -f
```

### Summary of system calls

```bash
sudo aureport -s
```

### Report events for today

```bash
sudo aureport --start today
```

`aureport` is useful when you want a summary instead of reading individual raw audit records.

---

## 11. Understanding audit log records

An audit event can contain multiple records that share the same event ID.

Example (simplified):

```text
type=SYSCALL msg=audit(1797180000.123:250): arch=c000003e syscall=257 success=yes uid=0 euid=0 comm="vi" exe="/usr/bin/vi" key="passwd_changes"

type=PATH msg=audit(1797180000.123:250): name="/etc/passwd" inode=123456 mode=0100644

type=PROCTITLE msg=audit(1797180000.123:250): proctitle=...
```

Important fields:

| Field | Meaning |
|---|---|
| `type` | Type of audit record |
| `msg=audit(...)` | Event timestamp and serial number |
| `syscall` | System call number |
| `success` | Whether the operation succeeded |
| `uid` | Real user ID |
| `euid` | Effective user ID |
| `comm` | Command name |
| `exe` | Executable path |
| `key` | Audit rule key |
| `name` | File or path involved |

The same event ID can appear in multiple records because an event may contain details about the system call, file path, process title and other information.

---

## 12. Removing temporary audit rules

List current rules:

```bash
sudo auditctl -l
```

Remove the temporary rule for `/etc/passwd`:

```bash
sudo auditctl -W /etc/passwd -p wa -k passwd_changes
```

The capital `-W` removes a matching watch rule.

To remove all audit rules:

```bash
sudo auditctl -D
```

**Warning:** `auditctl -D` deletes all currently loaded rules. Do not use it on a production system unless you understand the consequences.

It does not remove the persistent `.rules` files. Those files can be loaded again.

To remove a persistent rule, edit or delete the corresponding file under `/etc/audit/rules.d/`, then reload:

```bash
sudo augenrules --load
```

---

## 13. Audit rule immutability

Audit rules can be locked so that they cannot be changed until the system reboots.

A common final rule is:

```text
-e 2
```

This makes the audit configuration immutable for the running system.

Add it at the end of the final rules file, after all other rules.

For example:

```text
/etc/audit/rules.d/99-finalize.rules
```

Contents:

```text
-e 2
```

Load the rules during a maintenance window:

```bash
sudo augenrules --load
```

After the audit system is locked, changes to rules require a reboot.

**Important:** Do not enable `-e 2` while you are still learning or testing rules. Finalize and verify your rules first. If a rule is wrong, you may need a reboot to correct the active configuration.

---

## 14. Audit log rotation and storage

Audit logs can grow quickly.

Check the configuration:

```bash
sudo vi /etc/audit/auditd.conf
```

Review:

```ini
max_log_file
num_logs
max_log_file_action
space_left
admin_space_left
```

These settings help control log size, rotation and low-disk-space responses.

Monitor available disk space:

```bash
df -h
```

Check the audit log directory:

```bash
sudo du -sh /var/log/audit/
```

Do not delete audit logs casually. They may be needed for incident investigation and compliance.

Configure retention and backups according to your security requirements.

---

## 15. Auditd troubleshooting

### Check the service

```bash
sudo systemctl status auditd
```

### Check audit status

```bash
sudo auditctl -s
```

### Check loaded rules

```bash
sudo auditctl -l
```

### Check audit log

```bash
sudo tail -n 50 /var/log/audit/audit.log
```

### Check daemon messages

```bash
sudo journalctl -u auditd
```

### Check disk space

```bash
df -h /var/log/audit
```

### Check lost events

```bash
sudo auditctl -s
```

Look at the `lost` field.

If it is increasing, the system may be losing audit events. Investigate audit load, storage, backlog configuration and system performance.

### Common problems

| Problem | What to check |
|---|---|
| No audit events | Is auditd running? Is auditing enabled? |
| Rule not working | Is the rule loaded? Does the path or event match? |
| Rule disappears after reboot | Is it stored under `/etc/audit/rules.d/`? |
| Logs growing too quickly | Review rule scope and log rotation |
| Events lost | Check `auditctl -s`, backlog and system load |
| Cannot modify rules | Check whether immutable mode `-e 2` is active |

---

## 16. SELinux and auditd: how they work together

SELinux and auditd are related, but they do different jobs.

| SELinux | auditd |
|---|---|
| Enforces access-control policy | Records selected security events |
| Can deny access | Records audit events, including SELinux denials |
| Uses labels and policy | Uses audit rules and event records |
| Uses `getenforce` | Uses `auditctl -s` |
| Uses `semanage` | Uses `auditctl` |
| Uses `restorecon` | Uses `augenrules` |
| Troubleshooting uses `sealert` | Searching uses `ausearch` |

### Example

Apache tries to read a file with an incorrect SELinux label.

1. SELinux checks the access request.
2. SELinux denies the operation.
3. An AVC denial can be recorded in the audit system.
4. You search for the denial:

```bash
sudo ausearch -m AVC -ts recent
```

5. You analyse it:

```bash
sudo sealert -a /var/log/audit/audit.log
```

6. You correct the file label if that is the cause.

This is how the two security mechanisms complement each other.

---

## 17. Practical exercises

### Exercise 1: Install and inspect

```bash
sudo dnf install audit
sudo systemctl enable --now auditd
sudo auditctl -s
```

### Exercise 2: Monitor account changes

Create:

```bash
sudo vi /etc/audit/rules.d/account-monitor.rules
```

Add:

```text
-w /etc/passwd -p wa -k account_changes
-w /etc/shadow -p wa -k password_changes
```

Load:

```bash
sudo augenrules --load
```

Verify:

```bash
sudo auditctl -l
```

### Exercise 3: Generate an event

Make a controlled change to a test file or, in a lab environment, create a test account.

Search:

```bash
sudo ausearch -k account_changes -i
```

### Exercise 4: Generate a report

```bash
sudo aureport -au
```

### Exercise 5: Monitor SELinux configuration

Add:

```text
-w /etc/selinux/ -p wa -k selinux_changes
```

Load:

```bash
sudo augenrules --load
```

Search:

```bash
sudo ausearch -k selinux_changes -i
```

### Exercise 6: Inspect audit health

```bash
sudo auditctl -s
sudo systemctl status auditd
df -h /var/log/audit
```

---

## 18. Commands to remember

| Command | Purpose |
|---|---|
| `systemctl status auditd` | Check audit daemon |
| `auditctl -s` | Check audit system status |
| `auditctl -l` | List active rules |
| `auditctl -w` | Add a temporary watch rule |
| `auditctl -D` | Delete all active rules |
| `augenrules --load` | Load persistent rules |
| `ausearch` | Search audit events |
| `aureport` | Generate audit reports |
| `tail -f /var/log/audit/audit.log` | Watch the audit log |
| `journalctl -u auditd` | View auditd service messages |

**Learning order:** Install → Service → Configuration → Rules → File monitoring → Command monitoring → `ausearch` → `aureport` → Troubleshooting → Immutable rules.
