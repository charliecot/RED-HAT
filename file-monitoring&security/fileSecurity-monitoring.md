# Linux File Storage, Mounting and File Security

## 1. What is a filesystem?

A filesystem is a method used by an operating system to organize, store and retrieve files on a storage device.

Examples:

| Filesystem | Description |
|---|---|
| ext4 | Common Linux filesystem. |
| XFS | Common on Red Hat Enterprise Linux. |
| Btrfs | Supports features such as snapshots and subvolumes. |
| FAT32 | Common on removable storage devices. |
| exFAT | Common for removable storage and cross-platform use. |
| NTFS | Common on Windows. |
| NFS | Network filesystem used to access remote storage. |
| tmpfs | Temporary filesystem that uses memory and possibly swap. |

Important distinction:

- A disk is a physical storage device.
- A partition is a section of a disk.
- A filesystem organizes data inside a partition or other storage volume.
- A mount point is the directory where Linux makes that filesystem accessible.

## 2. What is mounting?

Mounting means attaching a filesystem to a directory in the Linux directory tree.

For example:

```bash
sudo mount /dev/sdb1 /mnt
```

This attaches the filesystem on `/dev/sdb1` to `/mnt`.

You can now access its files through:

```bash
ls /mnt
```

The directory `/mnt` is called the mount point.

### Common mount points

| Directory | Purpose |
|---|---|
| `/` | Root filesystem. |
| `/home` | User home directories. |
| `/boot` | Boot files. |
| `/boot/efi` | EFI system partition on UEFI systems. |
| `/var` | Variable data, logs and application data. |
| `/tmp` | Temporary files. |
| `/mnt` | Common temporary/manual mount location. |
| `/media` | Common location for removable media. |

## 3. How to identify storage devices

List disks and partitions:

```bash
lsblk
```

Show filesystem types:

```bash
lsblk -f
```

Display filesystem UUIDs:

```bash
sudo blkid
```

Show currently mounted filesystems:

```bash
findmnt
```

Display disk usage:

```bash
df -h
```

Display filesystem types:

```bash
df -Th
```

Example:

```text
NAME   FSTYPE  SIZE MOUNTPOINTS
sda            100G
├─sda1 vfat    600M /boot/efi
├─sda2 xfs       1G /boot
└─sda3 xfs    98.4G /
sdb    ext4     20G
```

Here, `/dev/sdb` is another disk containing an ext4 filesystem.

## 4. What is /etc/fstab?

`/etc/fstab` means filesystem table.

It is a configuration file that tells Linux which filesystems should be mounted, where they should be mounted and which options should be used.

The file is located at:

```text
/etc/fstab
```

View it:

```bash
cat /etc/fstab
```

Edit it:

```bash
sudo nano /etc/fstab
```

A typical entry looks like:

```text
UUID=xxxx-xxxx  /data  xfs  defaults  0  0
```

This tells Linux to mount the filesystem identified by the UUID at `/data`, using the XFS filesystem driver and the specified options.

## 5. The six fields in /etc/fstab

Every ordinary fstab entry has six fields.

```text
<device> <mount-point> <filesystem-type> <options> <dump> <fsck-order>
```

Example:

```text
UUID=1234-ABCD  /data  xfs  defaults  0  0
```

### Field 1: Device

Identifies the filesystem to mount.

Examples:

```text
/dev/sdb1
UUID=1234-ABCD
LABEL=DATA
```

UUID is generally preferred because device names such as `/dev/sdb1` can change when hardware or disk detection order changes.

### Field 2: Mount point

The directory where the filesystem will be attached.

Examples:

```text
/
/home
/boot
/data
/tmp
```

The mount point must exist before mounting an ordinary filesystem there.

### Field 3: Filesystem type

Identifies the filesystem.

Examples:

```text
ext4
xfs
vfat
ntfs
nfs
tmpfs
swap
```

For example:

```text
UUID=1234-ABCD /data xfs defaults 0 0
```

### Field 4: Mount options

Controls how the filesystem is mounted.

Examples:

```text
defaults
ro
rw
noexec
nosuid
nodev
```

You can combine multiple options using commas:

```text
defaults,nodev,nosuid,noexec
```

### Field 5: Dump

Historically used by the `dump` backup utility.

Common values:

- `0` means do not use this filesystem for dump scheduling.
- `1` means enable dump scheduling.

Most modern installations use `0`.

### Field 6: Filesystem check order

Controls the order in which filesystem checks are performed during boot.

Common values:

- `0` means do not run the traditional boot-time fsck check for this entry.
- `1` is traditionally used for the root filesystem.
- `2` is traditionally used for other filesystems that need checking.

For example:

```text
UUID=xxxx / ext4 defaults 0 1
UUID=yyyy /home ext4 defaults 0 2
```

For XFS, normal boot-time fsck ordering is not used in the same way as ext filesystems, so `0` is commonly used.

---

# PART A: UNDERSTANDING MOUNT OPTIONS

## 6. What is defaults?

The `defaults` option selects the normal default mount options.

It commonly includes:

- `rw`: read and write.
- `suid`: allow set-user-ID and set-group-ID behavior.
- `dev`: interpret device files.
- `exec`: allow execution of programs.
- `auto`: allow mounting with `mount -a`.
- `nouser`: restrict ordinary users from mounting.
- `async`: use asynchronous I/O behavior.

Example:

```text
UUID=xxxx /data xfs defaults 0 0
```

You can add security restrictions to defaults:

```text
UUID=xxxx /data xfs defaults,nodev,nosuid,noexec 0 0
```

## 7. ro – Read-only

Mounts the filesystem as read-only.

Example:

```text
UUID=xxxx /backup ext4 ro 0 2
```

Users can read files but cannot modify the filesystem through this mount.

## 8. rw – Read and write

Allows reading and writing.

Example:

```text
UUID=xxxx /data ext4 rw 0 2
```

This is commonly the normal behavior.

## 9. noexec – Prevent execution

Prevents execution of programs directly from the mounted filesystem.

Example:

```text
tmpfs /tmp tmpfs defaults,noexec 0 0
```

This makes `/tmp` unsuitable as a location for directly executing programs.

Important:

`noexec` does not prevent every possible way of running code. An interpreter may still read a script from the filesystem, for example:

```bash
bash /tmp/script.sh
```

Therefore, `noexec` is an additional security control, not a complete malware-prevention mechanism.

## 10. nosuid – Disable SUID and SGID execution effects

Prevents set-user-ID and set-group-ID permission bits from changing the effective credentials when executing programs from that mounted filesystem.

Example:

```text
tmpfs /tmp tmpfs defaults,nosuid 0 0
```

Why is this important?

A setuid program may run with the effective user ID of its owner.

For example, a root-owned setuid executable can run with elevated privileges.

Using `nosuid` on an untrusted or temporary filesystem prevents those setuid/setgid privilege changes from taking effect there.

## 11. nodev – Do not interpret device files

Prevents device special files on the mounted filesystem from being treated as devices.

Example:

```text
tmpfs /tmp tmpfs defaults,nodev 0 0
```

Linux has special files that represent devices.

Examples include block devices and character devices.

Using `nodev` helps prevent a user from creating a device file on a filesystem and having it treated as an actual device.

## 12. The difference between noexec, nosuid and nodev

| Option | What it restricts |
|---|---|
| `noexec` | Direct execution of programs from the filesystem. |
| `nosuid` | Setuid/setgid privilege effects. |
| `nodev` | Interpretation of device special files. |

A common security combination is:

```text
defaults,nodev,nosuid,noexec
```

This is often appropriate for temporary storage locations, but it should not be blindly applied to every filesystem.

For example, applying `noexec` to `/usr` would break normal operation because executable programs are stored there.

---

# PART B: UNDERSTANDING TMPFS

## 13. What is tmpfs?

`tmpfs` is a temporary filesystem.

It uses virtual memory for storage and can use swap when necessary.

It is commonly used for temporary data.

Examples:

- `/tmp`
- `/run`
- `/dev/shm`

Unlike a normal disk filesystem, tmpfs does not normally preserve its contents after a reboot.

## 14. Understanding a tmpfs fstab entry

Example:

```text
tmpfs /tmp tmpfs defaults,nodev,nosuid,noexec 0 0
```

Breakdown:

| Field | Value | Meaning |
|---|---|---|
| Device/source | `tmpfs` | Temporary filesystem source. |
| Mount point | `/tmp` | Directory where it is mounted. |
| Filesystem type | `tmpfs` | Uses the tmpfs filesystem. |
| Options | `defaults,nodev,nosuid,noexec` | Normal defaults plus security restrictions. |
| Dump | `0` | No dump scheduling. |
| Fsck order | `0` | No traditional filesystem check. |

You can also limit its maximum size:

```text
tmpfs /tmp tmpfs defaults,size=1G,nodev,nosuid,noexec 0 0
```

This sets a maximum size of 1 GiB. It does not reserve all 1 GiB immediately.

Check:

```bash
findmnt /tmp
```

Or:

```bash
df -h /tmp
```

Important: A tmpfs filesystem is temporary, but it is not necessarily stored only in physical RAM. It can use swap.

---

# PART C: MOUNT COMMAND

## 15. Basic mount syntax

```bash
mount [options] DEVICE MOUNT_POINT
```

Example:

```bash
sudo mount /dev/sdb1 /mnt
```

This mounts `/dev/sdb1` at `/mnt`.

## 16. Mount using filesystem type

```bash
sudo mount -t ext4 /dev/sdb1 /mnt
```

The `-t` option specifies the filesystem type.

Other examples:

```bash
sudo mount -t xfs /dev/sdb1 /mnt
sudo mount -t vfat /dev/sdb1 /mnt
```

## 17. Mount with options

```bash
sudo mount -o ro /dev/sdb1 /mnt
```

Mount read-only.

Multiple options:

```bash
sudo mount -o nodev,nosuid,noexec /dev/sdb1 /mnt
```

## 18. Unmount a filesystem

Unmount:

```bash
sudo umount /mnt
```

You can also use the device:

```bash
sudo umount /dev/sdb1
```

Do not unmount a filesystem while applications are actively using it.

Check what is using a mount point:

```bash
sudo fuser -vm /mnt
```

## 19. Mount all filesystems in fstab

```bash
sudo mount -a
```

This attempts to mount filesystems configured in `/etc/fstab` that are not already mounted, excluding entries marked `noauto`.

This command is useful after editing fstab.

**Important:** Test your fstab changes before rebooting. A bad entry can cause boot delays or recovery problems.

## 20. Remount a filesystem

Change the mount options without completely unmounting the filesystem:

```bash
sudo mount -o remount,ro /data
```

Return it to read-write:

```bash
sudo mount -o remount,rw /data
```

Remounting may fail if the filesystem or its current usage does not permit the requested change.

---

# PART D: USER AND GROUP OWNERSHIP

## 21. Linux file ownership

Every ordinary Linux file and directory has:

- An owner user.
- An owner group.
- Permission settings.

Check ownership:

```bash
ls -l
```

Example:

```text
-rw-r----- 1 john developers 500 file.txt
```

Breakdown:

| Part | Meaning |
|---|---|
| `-` | Regular file. |
| `rw-` | Owner permissions. |
| `r--` | Group permissions. |
| `---` | Other users' permissions. |
| `john` | File owner. |
| `developers` | File group. |
| `500` | File size in bytes. |
| `file.txt` | File name. |

## 22. Change file ownership using chown

Syntax:

```bash
chown USER FILE
```

Example:

```bash
sudo chown john file.txt
```

Change both user and group:

```bash
sudo chown john:developers file.txt
```

Change ownership recursively:

```bash
sudo chown -R john:developers /data
```

Be careful with recursive ownership changes.

## 23. Change group ownership using chgrp

```bash
sudo chgrp developers file.txt
```

Recursively:

```bash
sudo chgrp -R developers /data
```

## 24. Linux file permissions

Linux has three basic permission types:

| Permission | Symbol | Meaning |
|---|---|---|
| Read | `r` | Read file contents or list directory contents. |
| Write | `w` | Modify file contents or directory entries. |
| Execute | `x` | Execute a file or traverse a directory. |

There are three permission classes:

- Owner (`u`).
- Group (`g`).
- Others (`o`).

Example:

```text
-rwxr-xr--
```

This means:

- Owner: read, write and execute.
- Group: read and execute.
- Others: read only.

## 25. Change permissions using chmod

Example:

```bash
chmod 755 script.sh
```

This gives:

- Owner: read, write, execute.
- Group: read and execute.
- Others: read and execute.

Another example:

```bash
chmod 640 file.txt
```

This gives:

- Owner: read and write.
- Group: read only.
- Others: no permissions.

Symbolic examples:

```bash
chmod u+x script.sh
chmod g-w file.txt
chmod o-r file.txt
```

## 26. Numeric permission calculation

Linux permission values:

| Permission | Value |
|---|---|
| Read | 4 |
| Write | 2 |
| Execute | 1 |

Add the values.

Example:

```text
7 = 4 + 2 + 1 = rwx
6 = 4 + 2     = rw-
5 = 4 + 1     = r-x
4 = 4         = r--
```

Therefore:

```bash
chmod 750 directory
```

Means:

```text
Owner: rwx
Group: r-x
Others: ---
```

---

# PART E: SPECIAL PERMISSIONS

## 27. SUID – Set User ID

SUID is a special permission used on executable files.

When an executable with SUID is run, it normally runs with the effective user ID of the file owner.

Example:

```bash
chmod u+s program
```

Numeric form:

```bash
chmod 4755 program
```

The leading `4` represents SUID.

Check:

```bash
ls -l program
```

You may see:

```text
-rwsr-xr-x
```

The `s` in the owner's execute position indicates SUID.

Security warning:

SUID programs can create privilege-escalation risks if incorrectly written or configured.

## 28. SGID – Set Group ID

SGID has two important uses.

### On executable files

The program runs with the effective group ID of the file's group.

### On directories

New files and directories created inside inherit the directory's group ownership.

Example:

```bash
sudo mkdir /shared
sudo chown root:developers /shared
sudo chmod 2770 /shared
```

The leading `2` enables SGID.

New files created inside `/shared` normally inherit the `developers` group.

Check:

```bash
ls -ld /shared
```

You may see:

```text
drwxrws--- root developers /shared
```

## 29. Sticky bit

The sticky bit is commonly used on shared directories.

It prevents ordinary users from deleting or renaming files belonging to other users inside that directory.

Example:

```bash
sudo chmod +t /shared
```

Numeric form:

```bash
sudo chmod 1777 /shared
```

Check:

```bash
ls -ld /shared
```

Example:

```text
drwxrwxrwt
```

The final `t` indicates the sticky bit.

### Why is the sticky bit important?

Consider `/tmp`.

Many users can create files there.

Without the sticky bit, a user with write permission to the directory could delete another user's file.

With the sticky bit, ordinary users can generally delete or rename only files they own, files owned by the directory owner, or files for which they have appropriate privileges.

A typical `/tmp` directory has permissions:

```text
drwxrwxrwt
```

---

# PART F: UMASK

## 30. What is umask?

`umask` determines which permission bits are removed when new files and directories are created.

It is a permission mask, not a command that directly changes existing files.

Check the current value:

```bash
umask
```

Example:

```text
0022
```

Typical default permissions before applying umask:

- Files: `666`.
- Directories: `777`.

With umask `022`:

```text
Files:       666 - 022 = 644
Directories: 777 - 022 = 755
```

The result is:

- New files: `rw-r--r--`.
- New directories: `rwxr-xr-x`.

Set a new umask:

```bash
umask 027
```

This normally results in:

```text
Files:       640
Directories: 750
```

For a persistent user setting, configure the appropriate shell startup file, such as:

```text
~/.bashrc
```

or a system-wide login configuration, depending on the login environment.

---

# PART G: ACL – ACCESS CONTROL LISTS

## 31. What is an ACL?

Traditional Linux permissions provide access for:

- Owner.
- Group.
- Others.

ACLs allow more specific permissions for additional users and groups.

For example, you can give `alice` read access to a file without making her the owner or changing the main group.

## 32. Install ACL tools

On Red Hat:

```bash
sudo dnf install acl -y
```

## 33. View ACL permissions

```bash
getfacl file.txt
```

## 34. Give a user additional access

Give Alice read and write permission:

```bash
sudo setfacl -m u:alice:rw file.txt
```

Give a group read access:

```bash
sudo setfacl -m g:developers:r file.txt
```

Remove Alice's ACL entry:

```bash
sudo setfacl -x u:alice file.txt
```

Remove all extended ACL entries:

```bash
sudo setfacl -b file.txt
```

ACLs are useful when normal owner/group permissions are not flexible enough.

---

# PART H: IMPORTANT FSTAB SECURITY EXAMPLES

## 35. Secure a temporary filesystem

Example:

```text
tmpfs /tmp tmpfs defaults,size=1G,nodev,nosuid,noexec 0 0
```

Explanation:

- `tmpfs`: temporary filesystem.
- `/tmp`: mount location.
- `tmpfs`: filesystem type.
- `defaults`: standard mount behavior.
- `size=1G`: maximum size of 1 GiB.
- `nodev`: do not interpret device files.
- `nosuid`: ignore SUID/SGID privilege effects.
- `noexec`: prevent direct execution from the mount.
- `0`: no dump scheduling.
- `0`: no traditional filesystem check.

This is an example, not a universal requirement. Some applications may need to execute temporary programs or use special files in temporary locations.

## 36. Secure a separate /home filesystem

Example:

```text
UUID=xxxx-xxxx /home xfs defaults,nodev 0 0
```

This prevents device files from being interpreted through that mount.

You may also consider `nosuid` depending on the environment.

Avoid blindly adding `noexec` because some user applications expect executable files or scripts under home directories.

## 37. Secure a separate /var/tmp filesystem

Example:

```text
tmpfs /var/tmp tmpfs defaults,nodev,nosuid,noexec 0 0
```

This example places `/var/tmp` in temporary memory-backed storage.

However, `/var/tmp` is traditionally intended for temporary files that survive reboots. Mounting it as tmpfs changes that behavior and may not be appropriate for every system.

If using a persistent disk filesystem instead, apply suitable security options to that filesystem.

## 38. Secure a separate /var filesystem

Example:

```text
UUID=xxxx-xxxx /var xfs defaults,nodev 0 0
```

Be careful with mount options on `/var`, because services store important data there.

Do not add `noexec` without testing application requirements.

---

# PART I: TESTING FSTAB SAFELY

## 39. Before editing fstab

Make a backup:

```bash
sudo cp /etc/fstab /etc/fstab.backup
```

Inspect existing entries:

```bash
cat /etc/fstab
```

Check UUIDs:

```bash
sudo blkid
```

## 40. After editing fstab

Test the file:

```bash
sudo findmnt --verify
```

Then attempt to mount entries:

```bash
sudo mount -a
```

Check mounted filesystems:

```bash
findmnt
```

Check a particular mount:

```bash
findmnt /tmp
```

If a mount fails, read the error and inspect:

```bash
sudo journalctl -b
```

Do not reboot until you have resolved any important fstab errors.

---

# PART J: IMPORTANT SECURITY DIFFERENCES

## 41. Mount security versus file permissions

These are two different layers of protection.

### Mount security

Controls what can happen through a mounted filesystem.

Examples:

- `noexec`
- `nosuid`
- `nodev`
- `ro`

### File security

Controls who can access individual files and directories.

Examples:

- `chmod`
- `chown`
- `chgrp`
- `setfacl`
- `umask`
- SUID
- SGID
- Sticky bit

For good security, you may need both.

## 42. Quick reference table

| Tool or option | Purpose |
|---|---|
| `fstab` | Defines persistent mount configuration. |
| `mount` | Attaches a filesystem. |
| `umount` | Detaches a filesystem. |
| `findmnt` | Displays mount information. |
| `lsblk` | Displays block devices. |
| `blkid` | Displays filesystem identifiers. |
| `df -h` | Displays filesystem usage. |
| `chmod` | Changes permissions. |
| `chown` | Changes owner and group. |
| `chgrp` | Changes group ownership. |
| `umask` | Controls default permissions on new objects. |
| `setfacl` | Changes ACL permissions. |
| `getfacl` | Displays ACL permissions. |
| `noexec` | Prevents direct execution from a mount. |
| `nosuid` | Disables SUID/SGID privilege effects on a mount. |
| `nodev` | Disables device-file interpretation on a mount. |
| `ro` | Mounts read-only. |
| `rw` | Mounts read-write. |
| `sticky bit` | Restricts deletion/renaming in shared directories. |
| `SGID` | Can enforce group inheritance on directories. |
| `SUID` | Changes effective user identity when executing a program. |

# PART K: PRACTICAL LAB

## Lab 1: Understand your current storage

Run:

```bash
lsblk -f
findmnt
df -Th
sudo blkid
```

Identify:
- Your root filesystem.
- Your boot filesystem.
- Your EFI partition, if present.
- Your filesystem types.
- Your mount points.

## Lab 2: Understand /tmp

Run:

```bash
findmnt /tmp
ls -ld /tmp
df -h /tmp
```

Check:
- Is `/tmp` mounted separately?
- Is it tmpfs?
- What mount options are active?
- Does the directory have the sticky bit?

## Lab 3: Practise file ownership

```bash
sudo mkdir /shared
sudo groupadd developers
sudo useradd alice
sudo useradd bob
sudo usermod -aG developers alice
sudo usermod -aG developers bob
sudo chown root:developers /shared
sudo chmod 2770 /shared
```

Log in again as Alice and Bob, or use a new login session, so their supplementary group membership is refreshed.

Check:

```bash
ls -ld /shared
```

## Lab 4: Practise the sticky bit

```bash
sudo chmod 1777 /shared
```

Check:

```bash
ls -ld /shared
```

Understand why ordinary users cannot normally delete one another's files from this shared directory.

## Lab 5: Practise ACLs

```bash
sudo touch /shared/example.txt
sudo setfacl -m u:alice:rw /shared/example.txt
getfacl /shared/example.txt
```

Check how ACLs extend ordinary permissions.

---

# FINAL CONCEPTS TO REMEMBER

1. A filesystem organizes data.
2. A partition is a section of a storage device.
3. A mount point is the directory where a filesystem is attached.
4. `/etc/fstab` defines persistent mount settings.
5. `mount` attaches a filesystem.
6. `umount` detaches it.
7. `noexec`, `nosuid` and `nodev` provide mount-level security restrictions.
8. `tmpfs` is temporary memory-backed storage that can also use swap.
9. `chmod` controls permissions.
10. `chown` controls ownership.
11. `umask` controls default permissions for newly created objects.
12. ACLs allow more specific access permissions.
13. SUID, SGID and sticky bit are special permission mechanisms.

**Remember:** Mount options protect a filesystem at the mount level, while Linux permissions and ACLs control access to files and directories. They complement each other.
