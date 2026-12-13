# Red Hat Linux: SELinux Administration and Troubleshooting

## 1. What is SELinux?

SELinux means **Security-Enhanced Linux**.

It is a Linux security mechanism that controls what processes can access, even when normal Linux permissions appear to allow access.

Linux has traditional permissions:
- Owner
- Group
- Others
- Read, write, and execute permissions

These are called Discretionary Access Control (DAC).

SELinux provides an additional security layer called **Mandatory Access Control (MAC)**.

### Example

Imagine that:
- Apache runs as the `apache` user.
- A website file belongs to `apache`.
- The file has permission `644`.

Traditional Linux permissions might allow Apache to read the file.

However, SELinux can still deny access if the file has an unsuitable SELinux label.

Therefore:

**Normal Linux permissions and SELinux policy must both allow access.**

## 2. Why SELinux is important

SELinux helps to:
1. Restrict compromised services.
2. Prevent services from accessing unrelated files.
3. Limit what applications can do.
4. Reduce the damage caused by an application vulnerability.
5. Control access to files, directories, ports, and other resources.

### Example

If an attacker exploits Apache, SELinux can restrict Apache from reading sensitive files such as SSH private keys or changing system configuration.

SELinux does not replace:
- Firewalls
- File permissions
- Software updates
- Authentication
- Application security

It adds another security boundary.

---

## 3. SELinux configuration file

The main configuration file is:

```bash
/etc/selinux/config
```

View it:

```bash
cat /etc/selinux/config
```

Example:

```ini
SELINUX=enforcing
SELINUXTYPE=targeted
```

### Meaning of the settings

`SELINUX` controls the SELinux operating mode.

`SELINUXTYPE` selects the SELinux policy.

Common policy types include:

| Policy | Meaning |
|---|---|
| targeted | Applies targeted restrictions to selected services and processes. |
| minimum | A smaller targeted policy, where supported. |
| mls | Multi-Level Security policy. |

The commonly used RHEL policy is `targeted`.

### SELinux modes

There are three modes:

#### 1. Enforcing

```ini
SELINUX=enforcing
```

SELinux enforces policy rules.

If a process attempts an operation that policy does not permit, SELinux denies it and records an event.

This is the recommended production mode.

#### 2. Permissive

```ini
SELINUX=permissive
```

SELinux does not enforce denials. It records policy violations instead.

Useful for troubleshooting and policy development.

It is not equivalent to disabling SELinux.

#### 3. Disabled

```ini
SELINUX=disabled
```

SELinux is disabled.

Avoid disabling SELinux as a troubleshooting shortcut. On modern RHEL systems, changing to disabled mode can require boot configuration changes and a full relabel when SELinux is enabled again.

**Important:** Changes in `/etc/selinux/config` normally take effect after reboot. Use `setenforce` for a temporary runtime mode change.

---

## 4. Check SELinux mode

### getenforce

```bash
getenforce
```

Possible results:

```text
Enforcing
Permissive
Disabled
```

### sestatus

```bash
sestatus
```

Displays more detailed information, including:
- SELinux status
- Current mode
- Configured mode
- Loaded policy name
- Policy version

### Change mode temporarily

Switch to permissive:

```bash
sudo setenforce 0
```

Switch back to enforcing:

```bash
sudo setenforce 1
```

Check:

```bash
getenforce
```

`setenforce` does not permanently change the setting in `/etc/selinux/config`.

Use it only as a controlled troubleshooting test. Restore enforcing mode after the test.

---

## 5. Understanding SELinux contexts and labels

SELinux assigns labels to files, directories, processes, ports, and other resources.

A label is called an SELinux context.

### View file labels

```bash
ls -Z
```

For one file:

```bash
ls -Z /etc/passwd
```

For a directory recursively:

```bash
ls -ZR /var/www
```

### Example context

```text
system_u:object_r:httpd_sys_content_t:s0
```

A context contains four main fields:

| Field | Meaning |
|---|---|
| system_u | SELinux user |
| object_r | SELinux role |
| httpd_sys_content_t | SELinux type |
| s0 | Security level |

The **type** is especially important in the commonly used targeted policy.

For example:

`httpd_sys_content_t` identifies content that the Apache HTTP server is allowed to read under the relevant policy.

Other examples:

| Type | General purpose |
|---|---|
| httpd_sys_content_t | Web content Apache can read |
| httpd_sys_rw_content_t | Web content Apache may read and write |
| httpd_log_t | Apache log files |
| httpd_config_t | Apache configuration files |
| user_home_t | User home directory content |
| var_t | General files under certain `/var` locations |
| default_t | Generic default label, often unsuitable for service access |

Do not choose a type only because its name looks appropriate. Check the policy and the service's required access.

### View process contexts

```bash
ps -eZ
```

For Apache:

```bash
ps -eZ | grep httpd
```

### View the context of the current shell

```bash
id -Z
```

### View a file's security context

```bash
stat -c '%n %C' /var/www/html/index.html
```

---

## 6. How to know a file's content type

There are two different meanings of "file type" in Linux.

### A. File format or MIME type

Use:

```bash
file /var/www/html/index.html
```

To see the MIME type:

```bash
file --mime-type /var/www/html/index.html
```

Example:

```text
text/html
```

This identifies the file's content format.

### B. SELinux file type

Use:

```bash
ls -Z /var/www/html/index.html
```

Example:

```text
system_u:object_r:httpd_sys_content_t:s0
```

The SELinux type is:

```text
httpd_sys_content_t
```

Remember:

- `file` identifies the file format.
- `ls -Z` identifies the SELinux security context.

---

## 7. What is semanage?

`semanage` means SELinux policy management.

It is used to manage SELinux configuration, including:
- File-context rules
- Port labels
- Booleans
- Other policy settings

Install the management tools if necessary:

```bash
sudo dnf install policycoreutils-python-utils
```

For SELinux troubleshooting tools:

```bash
sudo dnf install setroubleshoot-server
```

Check available semanage commands:

```bash
semanage --help
```

Useful examples:

```bash
semanage fcontext -l
semanage port -l
semanage boolean -l
```

---

## 8. File contexts: fcontext

A file context rule tells SELinux what label should be assigned to a particular path.

The `semanage fcontext` command manages persistent file-context rules.

### List file-context rules

```bash
sudo semanage fcontext -l
```

Search for Apache-related rules:

```bash
sudo semanage fcontext -l | grep httpd
```

### Add a rule

Suppose you have a website directory:

```text
/srv/mywebsite
```

You want Apache to read its content.

Add a rule:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/mywebsite(/.*)?"
```

Meaning:

| Part | Meaning |
|---|---|
| `semanage fcontext` | Manage file-context rules |
| `-a` | Add a rule |
| `-t` | Specify the SELinux type |
| `httpd_sys_content_t` | Type Apache can read |
| `/srv/mywebsite` | Main directory |
| `(/.*)?` | Also match files and directories below it |

### Understanding the regular expression

The expression:

```text
/srv/mywebsite(/.*)?
```

Break it down:

- `/srv/mywebsite` matches the main directory.
- `()` groups an expression.
- `/` matches a slash.
- `.` matches any character.
- `*` means zero or more repetitions.
- `?` makes the grouped expression optional.

Therefore, the expression matches:

```text
/srv/mywebsite
/srv/mywebsite/index.html
/srv/mywebsite/css/style.css
/srv/mywebsite/images/logo.png
```

The expression is useful because you do not need to create a separate rule for every file.

---

## 9. restorecon: apply the correct labels

An important difference:

- `semanage fcontext` creates or changes the persistent labeling rule.
- `restorecon` applies the expected label to existing files and directories.

After adding the rule, run:

```bash
sudo restorecon -Rv /srv/mywebsite
```

Options:

| Option | Meaning |
|---|---|
| `-R` | Apply recursively |
| `-v` | Show changes |
| `-F` | Force a complete context reset, including customizable components; use carefully |

Check the result:

```bash
ls -Zd /srv/mywebsite
ls -ZR /srv/mywebsite
```

Check whether a path has its expected context:

```bash
matchpathcon /srv/mywebsite/index.html
```

Verify the actual label against the expected label:

```bash
matchpathcon -V /srv/mywebsite/index.html
```

### Restore a directory to its policy-defined labels

```bash
sudo restorecon -Rv /var/www/html
```

This restores the labels expected by the current file-context policy.

It does not mean "make every file an Apache file." The expected label depends on the path and the policy rules.

### Remove a custom file-context rule

First list the rule:

```bash
sudo semanage fcontext -l | grep mywebsite
```

Delete it:

```bash
sudo semanage fcontext -d "/srv/mywebsite(/.*)?"
```

Then restore the default labels:

```bash
sudo restorecon -Rv /srv/mywebsite
```

---

## 10. Another way: use equivalence rules

Suppose your normal web directory is:

```text
/var/www
```

But you want to use:

```text
/var/mywebsite
```

Instead of writing a new type rule, you can make the second path use the same labeling rules as the first:

```bash
sudo semanage fcontext -a -e /var/www /var/mywebsite
```

Apply:

```bash
sudo restorecon -Rv /var/mywebsite
```

Here:

- `-a` adds a rule.
- `-e` creates a path equivalence.
- `/var/www` is the reference path.
- `/var/mywebsite` is the alternative path.

Use this when the two directory trees should follow the same file-context rules.

---

## 11. SELinux booleans

A boolean is a switch that enables or disables a particular part of SELinux policy.

For example, a policy may prevent Apache from making certain network connections.

A boolean can enable that capability without writing a new SELinux policy module.

### List all booleans

```bash
getsebool -a
```

Search for Apache booleans:

```bash
getsebool -a | grep httpd
```

### Get explanations

```bash
semanage boolean -l
```

Search:

```bash
semanage boolean -l | grep httpd
```

### Enable a boolean temporarily

```bash
sudo setsebool httpd_can_network_connect on
```

### Enable permanently

```bash
sudo setsebool -P httpd_can_network_connect on
```

`-P` makes the setting persistent across reboots.

### Disable it

```bash
sudo setsebool -P httpd_can_network_connect off
```

Examples of Apache booleans:

| Boolean | General purpose |
|---|---|
| httpd_can_network_connect | Allows Apache to initiate network connections where policy permits |
| httpd_can_network_connect_db | Allows Apache to connect to database services where policy permits |
| httpd_use_nfs | Allows Apache to use content on NFS under the relevant policy |
| httpd_use_cifs | Allows Apache to use content on CIFS/SMB under the relevant policy |
| httpd_unified | Changes how certain Apache content types are treated; understand its effect before enabling |

Always inspect the boolean description and current value before changing it.

---

## 12. SELinux ports

SELinux also labels network ports.

For example, Apache normally uses TCP port 80 for HTTP and TCP port 443 for HTTPS.

If Apache is configured to listen on a different port, SELinux may prevent it from binding to that port.

### List port labels

```bash
sudo semanage port -l
```

Search for HTTP ports:

```bash
sudo semanage port -l | grep http
```

### Add an Apache HTTP port

Suppose Apache should listen on TCP port 8080.

```bash
sudo semanage port -a -t http_port_t -p tcp 8080
```

Meaning:

- `-a`: Add a port rule.
- `-t http_port_t`: Assign the Apache HTTP port type.
- `-p tcp`: Use TCP.
- `8080`: The port number.

### Verify

```bash
sudo semanage port -l | grep http_port_t
```

### Modify an existing port rule

If port 8080 already has a different SELinux port type, use `-m` only after checking the existing assignment:

```bash
sudo semanage port -m -t http_port_t -p tcp 8080
```

Do not blindly modify a port that another service relies on.

### Remove a port rule

```bash
sudo semanage port -d -t http_port_t -p tcp 8080
```

Only remove a custom assignment after confirming that it is no longer required.

**Important:** SELinux port labeling is separate from firewall configuration. You may also need to permit TCP 8080 through `firewalld`.

---

## 13. Serving a website from a directory other than /var/www/html

This is an important practical exercise.

Normally, Apache serves content from:

```text
/var/www/html
```

But suppose you want to serve a website from:

```text
/srv/mywebsite
```

### Step 1: Install Apache

```bash
sudo dnf install httpd
```

### Step 2: Create the website directory

```bash
sudo mkdir -p /srv/mywebsite
```

### Step 3: Create a test page

```bash
echo '<h1>My SELinux Website</h1>' | sudo tee /srv/mywebsite/index.html
```

### Step 4: Set normal Linux permissions

```bash
sudo chown -R root:root /srv/mywebsite
sudo chmod -R 755 /srv/mywebsite
```

These permissions allow the Apache process to traverse the directories and read the page.

### Step 5: Add the SELinux file-context rule

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/mywebsite(/.*)?"
```

### Step 6: Apply the label

```bash
sudo restorecon -Rv /srv/mywebsite
```

Verify:

```bash
ls -Zd /srv/mywebsite
ls -Z /srv/mywebsite/index.html
```

You should see the `httpd_sys_content_t` type.

### Step 7: Configure Apache

Open:

```bash
sudo vi /etc/httpd/conf/httpd.conf
```

Find the existing DocumentRoot:

```apache
DocumentRoot "/var/www/html"
```

Change it to:

```apache
DocumentRoot "/srv/mywebsite"
```

Make sure the directory has a suitable Apache configuration block. For example:

```apache
<Directory "/srv/mywebsite">
    AllowOverride None
    Require all granted
</Directory>
```

Save the file.

### Step 8: Check Apache configuration

```bash
sudo httpd -t
```

Expected result:

```text
Syntax OK
```

### Step 9: Start Apache

```bash
sudo systemctl enable --now httpd
```

If it was already running:

```bash
sudo systemctl restart httpd
```

### Step 10: Test

```bash
curl http://localhost/
```

You should see:

```html
<h1>My SELinux Website</h1>
```

If remote clients must access the website, also configure the firewall:

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

**Remember:** Correct SELinux labels do not replace Linux file permissions, Apache configuration, or firewall rules.

---

## 14. Troubleshooting SELinux with sealert

`sealert` is a tool that analyses SELinux denial events and provides explanations and possible solutions.

It is provided by the `setroubleshoot-server` package on RHEL systems.

Install:

```bash
sudo dnf install setroubleshoot-server
```

### Check recent SELinux denial messages

```bash
sudo ausearch -m AVC,USER_AVC -ts recent
```

AVC means Access Vector Cache. AVC denial records describe access that SELinux has denied.

### Search the audit log

```bash
sudo grep "avc: denied" /var/log/audit/audit.log
```

### Analyse denials

```bash
sudo sealert -a /var/log/audit/audit.log
```

List available alert identifiers:

```bash
sudo sealert -l "*"
```

Analyse a specific alert:

```bash
sudo sealert -l ALERT_ID
```

Replace `ALERT_ID` with an identifier reported by the tool.

### What does sealert help you identify?

It can help identify:
- The process that was denied access.
- The file or resource involved.
- The requested operation.
- The SELinux type involved.
- Possible configuration corrections.

### Important troubleshooting rule

Do not immediately disable SELinux or generate a custom policy with `audit2allow`.

First check:
1. Are normal Linux permissions correct?
2. Is the file labeled correctly?
3. Is the process running in the expected SELinux domain?
4. Is a required boolean disabled?
5. Is the service using a non-standard port?
6. Is the service configured to use a non-standard directory?

A labeling problem is often the simplest explanation for a denial.

---

## 15. Common SELinux troubleshooting commands

| Command | Purpose |
|---|---|
| `getenforce` | Show current mode |
| `sestatus` | Show detailed SELinux status |
| `setenforce 0` | Temporarily switch to permissive |
| `setenforce 1` | Switch to enforcing |
| `ls -Z` | Show file labels |
| `ps -eZ` | Show process labels |
| `id -Z` | Show current user context |
| `semanage fcontext -l` | List file-context rules |
| `semanage port -l` | List SELinux port assignments |
| `semanage boolean -l` | List booleans and descriptions |
| `getsebool -a` | Show boolean states |
| `restorecon -Rv PATH` | Restore expected labels recursively |
| `matchpathcon PATH` | Show expected label |
| `matchpathcon -V PATH` | Verify actual label |
| `ausearch -m AVC -ts recent` | Search recent AVC events |
| `sealert -a /var/log/audit/audit.log` | Analyse audit log denials |

---

## 16. A practical troubleshooting sequence

Suppose Apache returns `403 Forbidden`.

Do not immediately change SELinux mode.

Run:

```bash
getenforce
```

Check Apache:

```bash
sudo systemctl status httpd
```

Check ordinary file permissions:

```bash
namei -l /srv/mywebsite/index.html
```

Check the SELinux labels:

```bash
ls -Zd /srv/mywebsite
ls -Z /srv/mywebsite/index.html
```

Compare expected labels:

```bash
matchpathcon -V /srv/mywebsite/index.html
```

Inspect denials:

```bash
sudo ausearch -m AVC -ts recent
```

Analyse them:

```bash
sudo sealert -a /var/log/audit/audit.log
```

Correct the identified issue.

For a known website-content labeling problem:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/mywebsite(/.*)?"
sudo restorecon -Rv /srv/mywebsite
```

Test again:

```bash
curl -I http://localhost/
```

---

## 17. Important safety notes

- Keep SELinux in enforcing mode for normal production use.
- Do not use `chmod 777` to solve SELinux denials.
- Do not assume that every Apache problem is caused by SELinux.
- Do not enable broad booleans without understanding their effect.
- Do not change port labels without checking existing assignments.
- Do not use `audit2allow` as the first troubleshooting step.
- Use `semanage` for persistent policy configuration and `restorecon` to apply file-context rules.
- Remember that SELinux policy and normal Linux permissions work together.

## 18. Practical exercises

1. Check the SELinux mode using `getenforce`.
2. Display the complete status using `sestatus`.
3. Display the SELinux context of `/etc/passwd`.
4. Display the context of Apache processes.
5. List all Apache-related file-context rules.
6. Create `/srv/mywebsite`.
7. Add an `index.html` file.
8. Give the directory the `httpd_sys_content_t` type using `semanage fcontext`.
9. Apply the label using `restorecon`.
10. Configure Apache to serve the directory.
11. Check the Apache configuration using `httpd -t`.
12. Test the website using `curl`.
13. List Apache SELinux booleans.
14. List SELinux port assignments.
15. Practise finding an AVC denial using `ausearch` and analysing it with `sealert`.

**Learning order:** Modes → Contexts → File types → `semanage fcontext` → `restorecon` → Booleans → Ports → Apache → Troubleshooting.
