# Linux monitoring, logging, security auditing and investigation

Ubuntu/Debian and RHEL/AlmaLinux/Rocky/Fedora reference. Examples assume systemd and a normal Linux host. WSL and containers may lack audit capabilities, SELinux, kernel access, or systemd services. Options differ by installed version. Use commands on systems you administer; logs can contain personal data and secrets.

## 1. Understand the monitoring layers

| Layer | Tools | Questions |
|---|---|---|
| Processes | ps, top, htop, pidstat | Which process consumes resources? |
| CPU/memory | uptime, free, vmstat, mpstat, sar | Is the host overloaded? |
| Storage | df, du, iostat, iotop | Space or I/O bottleneck? |
| Network | ss, ip, tcpdump, nstat | Which sockets and traffic exist? |
| Service logs | journalctl, systemctl, rsyslog | Why did a service fail? |
| Security audit | auditd, auditctl, ausearch, aureport | Who performed a monitored operation? |
| Mandatory access control | SELinux, AppArmor | Was access denied by security policy? |
| File integrity | AIDE, sha256sum | Did monitored files change? |

## 2. Installation

Ubuntu/Debian:
```bash
sudo apt update
sudo apt install auditd audispd-plugins rsyslog sysstat htop lsof tcpdump iotop logrotate aide
```
RHEL family (availability varies by release/repositories):
```bash
sudo dnf install audit rsyslog sysstat lsof tcpdump iotop logrotate aide policycoreutils-python-utils setroubleshoot-server
```
`htop` may require EPEL on enterprise distributions. `sudo systemctl enable --now auditd rsyslog` starts and enables both if installed. Check `systemctl status auditd rsyslog`.

## 3. Linux Audit subsystem: auditd

Kernel audit generates records; auditd collects them and writes the audit log; auditctl configures kernel rules; ausearch searches events; aureport summarizes; augenrules compiles persistent rules; audit plugins can forward events. Audit is different from normal application logging and shell history.

Files:
- `/etc/audit/auditd.conf`: daemon settings.
- `/etc/audit/rules.d/*.rules`: persistent rules.
- `/etc/audit/audit.rules`: compiled rule file, normally generated.
- `/var/log/audit/audit.log`: default audit log.
- `/etc/audit/plugins.d/`: plugin configurations on modern versions.

### 3.1 auditctl options

| Option | Purpose |
|---|---|
| -s | Kernel status: enabled, failure, PID, rate limit, backlog, lost |
| -l | List active rules |
| -e 0/1/2 | Disable / enable / lock audit configuration until reboot |
| -b N | Backlog limit |
| -r N | Message rate limit (0 unlimited) |
| -f 0/1/2 | Failure behavior silent / printk / panic |
| -a list,action | Append rule |
| -A list,action | Prepend rule |
| -d list,action | Delete matching syscall rule |
| -D | Delete rules; disruptive, avoid on production |
| -S syscall | Select syscall; can repeat |
| -F field=value | Filter event |
| -C field!=field | Compare supported fields |
| -k key | Assign search key |
| -w path | Legacy file watch |
| -p rwxa | Read/write/execute/attribute watch permissions |
| -W path | Remove matching watch |
| -R file | Read rules from file |
| --reset-lost | Reset lost-record counter if supported |

```bash
sudo auditctl -s
sudo auditctl -l
```
`lost` above zero suggests dropped audit records; investigate load, disk and backlog. Do not change failure mode to panic casually: it can stop the host.

### 3.2 Rule structure

`-a always,exit` records matching syscall exits. `never` excludes events; rule ordering matters. `-F arch=b64` selects 64-bit syscall table; on systems supporting 32-bit compatibility use corresponding b32 rules if relevant. `-F auid>=1000` filters original login UID (threshold varies by distro); `-F auid!=unset` excludes unset login IDs. `uid` real user, `euid` effective user, `auid` original authenticated identity, `exe` executable, `success` syscall outcome, `path` file, `dir` directory subtree, `perm` access type, `key` label.

```bash
sudo auditctl -a always,exit -F arch=b64 -F path=/etc/passwd -F perm=wa -k identity_changes
sudo auditctl -a always,exit -F arch=b64 -F path=/etc/shadow -F perm=wa -k identity_changes
sudo auditctl -a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=unset -F euid=0 -k privileged_exec
```
Legacy syntax: `sudo auditctl -w /etc/passwd -p wa -k identity_changes`. Modern syscall-style rules are preferred. Broad exec monitoring can expose command arguments and create large logs; limit scope.

### 3.3 Persistent rules

Create `/etc/audit/rules.d/50-local-security.rules` with:
```text
-a always,exit -F arch=b64 -F path=/etc/passwd -F perm=wa -k identity_changes
-a always,exit -F arch=b64 -F path=/etc/group -F perm=wa -k identity_changes
-a always,exit -F arch=b64 -F path=/etc/shadow -F perm=wa -k identity_changes
-a always,exit -F arch=b64 -F path=/etc/sudoers -F perm=wa -k sudo_changes
-a always,exit -F arch=b64 -F dir=/etc/sudoers.d/ -F perm=wa -k sudo_changes
```
```bash
sudo augenrules --check
sudo augenrules --load
sudo auditctl -l
```
Ensure paths exist and architecture matches. `--check` checks whether compiled rules need updating, not a complete syntax validator. Locked rules (`-e 2`) cannot be changed until reboot. Review existing rules before adding any.

### 3.4 auditd.conf

Illustrative policy, merge with existing file, not wholesale replacement:
```ini
log_file = /var/log/audit/audit.log
write_logs = yes
log_format = RAW
flush = INCREMENTAL_ASYNC
freq = 50
max_log_file = 50
num_logs = 10
max_log_file_action = ROTATE
space_left = 200
space_left_action = SYSLOG
admin_space_left = 100
admin_space_left_action = SYSLOG
disk_full_action = SUSPEND
disk_error_action = SUSPEND
```
Sizes in MB for these numeric settings. Choose space thresholds for actual partition size. SUSPEND stops audit writes until corrective action; strict environments may require stronger policy and dedicated storage. On RHEL follow supported auditd service commands, e.g. `sudo service auditd restart` where provided; some units refuse manual systemctl stop/restart. Check logs and status after changes.

### 3.5 ausearch

| Option | Use |
|---|---|
| -k key | Search rule key |
| -m type | Record type, e.g. AVC, USER_LOGIN |
| -ts / -te | Start/end time |
| -p PID | Process ID |
| -pp PPID | Parent PID |
| -ua UID | Login UID |
| -ui UID | User ID |
| -ue UID | Effective UID |
| -f filename | File |
| -x executable | Executable |
| -sc syscall | Syscall |
| -sv yes/no | Success/failure |
| -a eventid | Audit event serial |
| -i | Interpret numeric fields |
| -if file | Read specified input |
| --raw | Raw output |

```bash
sudo ausearch -k identity_changes -ts today -i
sudo ausearch -m USER_LOGIN -sv no -ts today -i
sudo ausearch -m AVC,USER_AVC -ts recent -i
sudo ausearch -f /etc/passwd -i
```
An event can span SYSCALL, PATH, CWD, EXECVE and PROCTITLE records sharing the same timestamp/serial. `success=yes` means the operation succeeded, not that it was authorized by organizational policy.

### 3.6 aureport

```bash
sudo aureport --summary
sudo aureport --auth --failed -i
sudo aureport --login -i
sudo aureport --file --summary -i
sudo aureport --executable --summary -i
sudo aureport --key --summary -i
sudo aureport --avc -i
sudo aureport --start today
```
Other reports: `--account`, `--config`, `--event`, `--host`, `--pid`, `--syscall`, `--terminal`, `--user`, `--success`, `--failed`, `--input file`. Consult `aureport --help`.

## 4. systemd journal and journalctl

`systemd-journald` captures structured logs from services, kernel and syslog sources. `journalctl` queries them.

| Option | Meaning |
|---|---|
| -u UNIT | Unit logs |
| -b [ID] | Boot, -1 previous boot |
| --list-boots | Available boots |
| -k | Kernel logs |
| -f | Follow |
| -n N | Last N entries |
| -e | Jump to end |
| -r | Reverse order |
| -p PRIORITY | Priority or range |
| -S / --since | Start time |
| -U / --until | End time |
| -g REGEX | Message regex, version dependent |
| -o FORMAT | Output format |
| --no-pager | No pager |
| --utc | UTC timestamps |
| --disk-usage | Journal storage use |
| --verify | Check journal consistency |
| --rotate | Rotate active journals |
| --vacuum-time= | Remove archived logs older than threshold |
| --vacuum-size= | Limit archived logs |
| --user | User journals |
| -D DIR | Read journal directory |
| --file=FILE | Read journal file |

```bash
sudo journalctl -u nginx -b -n 100 --no-pager
sudo journalctl -u ssh.service --since today   # Ubuntu commonly ssh
sudo journalctl -u sshd.service --since today  # RHEL commonly sshd
sudo journalctl -p warning -b
sudo journalctl -k -b -1
sudo journalctl _PID=1234
sudo journalctl _UID=1000
sudo journalctl -u nginx -o json-pretty
sudo journalctl -f -u nginx
```
Priority 0 emerg, 1 alert, 2 crit, 3 err, 4 warning, 5 notice, 6 info, 7 debug. `-p warning` includes more severe messages. `-o short-iso-precise`, `short-monotonic`, `verbose`, `json`, `cat`, `export` are useful output modes. Multiple different field matches are generally AND; repeated same field values OR; `+` joins alternatives.

### Persistent journal configuration

Create `/etc/systemd/journald.conf.d/60-local.conf`:
```ini
[Journal]
Storage=persistent
Compress=yes
SystemMaxUse=1G
SystemKeepFree=2G
MaxRetentionSec=30day
```
```bash
sudo mkdir -p /var/log/journal
sudo systemctl restart systemd-journald
sudo journalctl --flush
sudo journalctl --disk-usage
```
Adjust size limits to host capacity. `/run/log/journal` volatile, `/var/log/journal` persistent. Vacuum deletes archived data; do not vacuum evidence under retention/incident hold. `journalctl --verify` is not proof against all tampering.

## 5. rsyslog, syslog and logrotate

Traditional locations (if configured): Ubuntu `/var/log/syslog`, `/var/log/auth.log`; RHEL `/var/log/messages`, `/var/log/secure`; both `/var/log/audit/audit.log`, `/var/log/nginx/`, package-manager-specific logs. Some hosts use journal only.

`/etc/rsyslog.conf` main file, `/etc/rsyslog.d/*.conf` snippets. Selector `facility.priority action`: facilities authpriv, daemon, kern, mail, user, local0-local7. `*` any; `none` excludes; `=info` exact severity.

Example `/etc/rsyslog.d/40-local.conf`:
```text
local0.* /var/log/local-app.log
authpriv.* /var/log/local-auth.log
```
```bash
sudo rsyslogd -N1
sudo systemctl restart rsyslog
logger -p local0.info -t lab 'Test message'
sudo tail -F /var/log/local-app.log
```
`logger -p` priority, `-t` tag, `-i` PID, `-s` stderr, `-f` file. For central logging use authenticated TLS transport and buffering; plaintext UDP 514 can lose events and exposes content. Protect receiver access and retention.

### logrotate

`/etc/logrotate.conf`, `/etc/logrotate.d/`. Rotation limits disk usage but must respect evidence retention. Example for a simple application that reopens logs independently:
```text
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 root adm
}
```
Adjust owner/group and arrange service-specific log reopening (postrotate) if needed. `copytruncate` can lose records during copying; avoid for critical evidence. `sudo logrotate -d /etc/logrotate.conf` dry run; `-v` verbose; `-f` force (changes files); `-s` state file. Auditd and journald have their own rotation mechanisms.

## 6. SELinux and security denials

SELinux is mandatory access control, not a logging daemon. Common on RHEL family. `getenforce`, `sestatus`, `ls -Z`, `ps -eZ`, `id -Z` inspect status/context. Context includes user:role:type:level. Enforcing blocks disallowed actions; permissive logs but does not enforce; disabled has no SELinux enforcement.

```bash
sudo ausearch -m AVC,USER_AVC -ts recent -i
sudo journalctl -t setroubleshoot --since today
sudo sealert -a /var/log/audit/audit.log
sudo semanage fcontext -l
sudo semanage port -l
getsebool -a
```
AVC fields: `scontext` subject, `tcontext` target, `tclass` object class, `{ read }` permission, `permissive` whether denial was enforced. `audit2why` explains denials; do not blindly install generated allow rules from `audit2allow`.

Example Nginx/Apache static content directory on SELinux system:
```bash
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/myweb(/.*)?'
sudo restorecon -Rv /srv/myweb
ls -Zd /srv/myweb
```
`restorecon -n` preview, `-R` recursive, `-v` verbose. `semanage fcontext -m` modify existing mapping, `-d` delete, `-l` list. `chcon` is temporary relative to policy relabeling. `setsebool -P NAME on` persists a boolean; inspect its purpose first. `/etc/selinux/config` sets boot mode. Do not disable enforcement merely to fix a service.

Ubuntu commonly uses AppArmor: `sudo aa-status`, `sudo journalctl -k -g apparmor`, profiles `/etc/apparmor.d/`; `aa-enforce`, `aa-complain` (latter weakens enforcement). Fix profiles rather than broadly disabling them.

## 7. Process and performance monitoring

### ps

`ps aux` BSD style (all users, user-oriented, include no terminal); `ps -ef` all processes full format; `ps -eo pid,ppid,user,%cpu,%mem,stat,comm --sort=-%cpu`; `-p PID`, `-u USER`, `-C NAME`, `-L` threads, `-o` custom format. States R running/runnable, S interruptible sleep, D uninterruptible sleep, T stopped, Z zombie. `pstree -ap` process hierarchy; `pgrep -a nginx` match names and show command lines.

### top / htop

`top -b -n 3 -d 2`, `top -p PID`, `top -u USER`, `top -H`; interactive P CPU, M memory, T time, 1 individual CPUs, k signal, r renice, q quit. `htop -u USER`, `htop -p PID`, `htop -d 10`; F2 setup, F3 search, F4 filter, F5 tree, F6 sort, F9 signal, F10 quit. Signals: TERM graceful request, KILL immediate termination; use TERM first when appropriate.

### uptime/free/vmstat

`uptime` load average 1/5/15 minutes (runnable and uninterruptible tasks, not CPU percentage). Compare with `nproc` and I/O.
`free -h`, `free -m`, `free -s 2`: available memory is often more useful than free; cache is reclaimable.
`vmstat 1 5`, `vmstat -w`, `vmstat -s`, `vmstat -d`: r runnable, b blocked, si/so swap in/out, bi/bo block I/O, us user CPU, sy kernel, id idle, wa I/O wait, st stolen. First sample often averages since boot.

### sysstat: mpstat, pidstat, iostat, sar

```bash
mpstat -P ALL 1 5
pidstat -u -r -d -w 1 5
pidstat -t -p 1234 1 5
iostat -xz 1 5
sar -u 1 5
sar -r 1 5
sar -n DEV 1 5
sar -n TCP,ETCP 1 5
sar -q 1 5
```
`pidstat`: -u CPU, -r faults/memory, -d I/O, -w context switches, -t threads, -p PID. `iostat`: -x extended, -z omit inactive, -m MB/s, -y omit first since-boot report. await average I/O latency, aqu-sz queue, %util time device busy (not universal saturation metric for SSD/RAID). `sar`: -u CPU, -r memory, -S swap, -W swap activity, -b I/O, -d device, -q load, -n DEV/EDEV/TCP/ETCP network, -f historical file, -s/-e time boundaries. Enable distro-specific sysstat collection timers/service for historical data; commonly `/var/log/sysstat/` or `/var/log/sa/`.

### Storage and open files

```bash
df -hT
df -ih
du -xhd1 /var | sort -hr
sudo lsof +L1
sudo lsof -p 1234
sudo lsof -iTCP:443 -sTCP:LISTEN
sudo iotop -o
```
`df` filesystem space, `du` reachable file usage; deleted but open files can explain mismatch. `lsof -nP` numeric hosts/ports, `-u USER`, `-c NAME`, `+D DIR` recursive (expensive). `iotop -o` active I/O, `-b` batch, `-P` processes, `-a` accumulated (versions vary).

## 8. Network investigation: ss and tcpdump

`ss` socket statistics; does not scan remote hosts.

| Option | Purpose |
|---|---|
| -t / -u / -x / -w | TCP / UDP / Unix / raw |
| -a / -l | All / listening sockets |
| -n | Numeric |
| -p | Process information (permissions apply) |
| -e / -m / -i | Extended / memory / TCP internals |
| -o | Timer information |
| -s | Summary |
| -4 / -6 | IPv4 / IPv6 |
| -H | No header |
| -O | One line |
| -N NAME | Network namespace |

```bash
sudo ss -tulnp
ss -tan state established
ss -tan state time-wait
sudo ss -tnp '( sport = :443 or dport = :443 )'
ip -s link
ip route
nstat -az
```
LISTEN awaits connections; ESTAB connected; TIME-WAIT waits after closing; CLOSE-WAIT peer closed, local application has not finished closing. UDP often shows UNCONN. `Recv-Q`/`Send-Q` meanings differ for listeners vs connected sockets.

### tcpdump

```bash
sudo tcpdump -D
sudo tcpdump -i any -nn -c 50 'port 53'
sudo tcpdump -i eth0 -nn -s 96 -c 100 -w lab.pcap 'host 192.0.2.10'
tcpdump -nn -r lab.pcap
```
`-i` interface, `-n/-nn` no name/port resolution, `-c` packet limit, `-s` snapshot length, `-w` write pcap, `-r` read, `-v/-vv/-vvv` verbosity, `-e` link headers, `-A/-X` payload display, `-C` file size rotation, `-W` file count with rotation. Filters `host`, `src`, `dst`, `net`, `port`, `tcp`, `udp`, `icmp`, `and`, `or`, `not`. Capture only authorized traffic, minimize payload and secure capture files.

## 9. Service, kernel and login investigations

```bash
systemctl --failed
systemctl status nginx
systemctl show nginx -p MainPID -p ActiveState -p SubState
systemctl list-timers --all
systemctl cat nginx
sudo dmesg -T --level=err,warn
sudo journalctl -k -g 'Out of memory|oom-kill'
who -a
w
last -n 20
sudo lastb -n 20
lastlog
```
`dmesg -w` follow, `-l` levels, `-T` human time (can be inaccurate after suspend), `-k` kernel. `last` reads wtmp, `lastb` btmp where present; availability varies on newer systems. `who` current sessions, `w` activity, `lastlog` last login records. None alone is definitive audit evidence.

## 10. File integrity and evidence handling

```bash
sha256sum evidence.bin > evidence.bin.sha256
sha256sum -c evidence.bin.sha256
stat evidence.bin
```
A hash proves byte equality against a trusted reference, not authorship or acquisition time. Preserve original evidence, work on copies, record UTC acquisition time, operator, source, hash and custody transfers. Store reference hashes independently and protect from modification. AIDE uses a trusted baseline of file attributes/hashes; initialize on a known-clean system (`aide --init`), securely promote generated database per distro configuration, run `aide --check`; `--update` produces new baseline for reviewed changes. Consult `/etc/aide.conf` or `/etc/aide/aide.conf` and local package instructions.

## 11. Application and container monitoring

```bash
sudo nginx -t
sudo journalctl -u nginx --since '-30 min'
sudo tail -F /var/log/nginx/error.log
docker stats --no-stream
docker logs --tail 100 --timestamps CONTAINER
kubectl get pods -A
kubectl describe pod POD -n NAMESPACE
kubectl logs POD -n NAMESPACE --tail=100 --timestamps
kubectl logs POD -n NAMESPACE --previous
kubectl top pods -A
```
Kubernetes top requires Metrics API; container logs may vanish after deletion/rotation unless centralized. Docker access is highly privileged. For longer-term observability consider Prometheus/node_exporter (metrics), Grafana (dashboards), Loki or OpenSearch (logs), Wazuh (security monitoring). Restrict agents, endpoints and retention.

## 12. Practical investigation playbooks

### Service unavailable
1. `systemctl status nginx` and `journalctl -u nginx -b`.
2. `nginx -t` for syntax; `ss -tulnp` for listening socket.
3. `curl -v http://127.0.0.1` local check.
4. `ip route`, `firewall-cmd --list-all` or `ufw status` as appropriate.
5. Search SELinux AVC or AppArmor denials; correct specific causes.

### High CPU or memory
1. `uptime`, `free -h`, `vmstat 1 5`.
2. `top`, `pidstat -u -r 1 5`, `ps` to identify process.
3. Inspect service logs and OOM messages; distinguish sustained load from short spikes.

### Suspicious account or file change
1. Note UTC time, preserve relevant logs and copies; do not clear or rotate them.
2. Review `ausearch -k identity_changes -ts today -i`, login reports, journal SSH logs.
3. Compare `stat` and trusted hashes; correlate AUID, UID, PID, event IDs and timestamps.
4. Document findings; escalate to incident handling if warranted. Missing audit rules or logs mean you may not be able to reconstruct past activity.

## 13. Reference and version verification

`man auditd`, `man auditd.conf`, `man auditctl`, `man audit.rules`, `man ausearch`, `man aureport`, `man augenrules`, `man journalctl`, `man journald.conf`, `man rsyslog.conf`, `man logrotate`, `man semanage`, `man ss`, `man tcpdump`, `man sar`, `man pidstat`, `man iostat`. Use local help for exact supported switches; this is a practical reference, not an exhaustive list of every version-specific switch. Configuration examples require adaptation to host policy, available services and disk capacity.
