# apache2-utils: Installation, Commands and Usage

## 1. What is apache2-utils?

`apache2-utils` is a package containing command-line tools that help administrators manage authentication files, test HTTP server performance, and work with web-server logs.

On Ubuntu and Debian, you can install this package separately. You do **not** have to install or run the full Apache web server just to use tools such as `htpasswd` or `ab`.

Common utilities include:

| Command | Purpose |
|---|---|
| `htpasswd` | Creates and manages password files for HTTP Basic Authentication. |
| `ab` | ApacheBench; sends HTTP requests to measure server performance. |
| `htdbm` | Creates and manages DBM password databases. |
| `logresolve` | Resolves IP addresses in Apache log files into hostnames. |
| `rotatelogs` | Rotates log files, commonly when used with Apache piped logs. |

The exact tools and options can vary by distribution and package version.

## 2. Install apache2-utils

### Ubuntu / Debian

Update the package list:

```bash
sudo apt update
```

Install the package:

```bash
sudo apt install apache2-utils
```

Check that the package is installed:

```bash
dpkg -s apache2-utils
```

Find the location of a command:

```bash
command -v htpasswd
command -v ab
```

List files installed by the package:

```bash
dpkg -L apache2-utils
```

> `htpasswd -v` is not an installation check. It is used to verify a password against an existing password file.

## 3. htpasswd — manage HTTP authentication passwords

`htpasswd` creates and updates files containing usernames and password hashes. Web servers such as Apache and Nginx can use these files to protect pages or locations with HTTP Basic Authentication.

### 3.1 Create a password file

Create a directory for authentication files:

```bash
sudo mkdir -p /etc/apache2/auth
```

Create the first user:

```bash
sudo htpasswd -cB /etc/apache2/auth/users.htpasswd alice
```

You will be prompted to enter and confirm a password.

Meaning of the options:

- `-c`: Creates a new password file. **It overwrites the file if it already exists.**
- `-B`: Uses bcrypt to hash the password.
- `/etc/apache2/auth/users.htpasswd`: The password-file path.
- `alice`: The username to create.

Set suitable ownership and permissions. The web-server process must be able to read the file, but ordinary users should not be able to read it unnecessarily. On Ubuntu/Debian, a common arrangement is:

```bash
sudo chown root:www-data /etc/apache2/auth/users.htpasswd
sudo chmod 640 /etc/apache2/auth/users.htpasswd
```

Check that the file exists:

```bash
sudo ls -l /etc/apache2/auth/users.htpasswd
```

### 3.2 Add another user

Do not use `-c` when adding users to an existing file:

```bash
sudo htpasswd -B /etc/apache2/auth/users.htpasswd bob
```

If you use `-c` again, the existing file is replaced and its previous users are lost.

### 3.3 Change a user's password

Run the command again with the existing username:

```bash
sudo htpasswd -B /etc/apache2/auth/users.htpasswd alice
```

Enter the new password when prompted.

### 3.4 Delete a user

Use `-D`:

```bash
sudo htpasswd -D /etc/apache2/auth/users.htpasswd bob
```

### 3.5 Verify a user's password

Use `-v`:

```bash
sudo htpasswd -v /etc/apache2/auth/users.htpasswd alice
```

Enter the password when prompted. The command reports whether it matches the stored entry.

### 3.6 Useful htpasswd options

| Option | Meaning |
|---|---|
| `-c` | Create a new password file; overwrites an existing file. |
| `-B` | Use bcrypt hashing. |
| `-C cost` | Set bcrypt's cost factor; used with `-B`. Higher cost requires more processing. |
| `-D` | Delete a user from the password file. |
| `-v` | Verify a user's password. |
| `-n` | Display the password entry on standard output instead of updating a file. |
| `-i` | Read the password from standard input. Use carefully because input methods can expose secrets in scripts or shell history. |
| `-m` | Use Apache's MD5-based password format; not recommended for new password files. |
| `-s` | Use SHA-1; not recommended for password storage. |
| `-p` | Store plaintext passwords; insecure and should not be used. |

Prefer bcrypt (`-B`) for new password files. Avoid plaintext, SHA-1 and legacy MD5 password formats.

## 4. Configure Apache to use the password file

The password file does not protect a website by itself. Apache must be configured to use it.

For example, inside the relevant Apache virtual host or directory configuration:

```apache
<Directory /var/www/html/private>
    AuthType Basic
    AuthName "Restricted Area"
    AuthUserFile /etc/apache2/auth/users.htpasswd
    Require valid-user
</Directory>
```

Meaning:

- `AuthType Basic`: Enables HTTP Basic Authentication.
- `AuthName`: Sets the authentication prompt's displayed name (the realm).
- `AuthUserFile`: Specifies the password file.
- `Require valid-user`: Allows any username with a valid password in that file.

Make sure the directory exists and the Apache configuration points to the correct path.

Check Apache's configuration:

```bash
sudo apache2ctl configtest
```

If the result is `Syntax OK`, reload Apache:

```bash
sudo systemctl reload apache2
```

On Ubuntu/Debian, the required authentication modules are normally enabled with Apache. If needed, check or enable them:

```bash
sudo a2enmod auth_basic authn_file authz_user
sudo systemctl reload apache2
```

**Security:** HTTP Basic Authentication sends credentials in an HTTP header that is only protected in transit when HTTPS is used. Always use HTTPS on a real website. Do not expose the password file inside the public website directory.

## 5. Use htpasswd with Nginx

`htpasswd` is not limited to Apache. Nginx can also read a compatible password file.

Example Nginx configuration:

```nginx
location /private/ {
    auth_basic "Restricted Area";
    auth_basic_user_file /etc/apache2/auth/users.htpasswd;
}
```

Test and reload Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

The file path must be readable by the Nginx worker process. Use HTTPS to protect credentials in transit.

## 6. ab — ApacheBench performance testing

`ab` sends HTTP requests to a web server and reports basic performance measurements.

Example:

```bash
ab -n 100 -c 10 https://example.com/
```

Meaning:

- `-n 100`: Send 100 requests in total.
- `-c 10`: Run up to 10 requests concurrently.
- `https://example.com/`: The URL to test.

Other useful options:

| Option | Meaning |
|---|---|
| `-n number` | Total number of requests. |
| `-c number` | Number of concurrent requests. |
| `-t seconds` | Run the test for a specified time instead of using a request count. |
| `-k` | Enable HTTP Keep-Alive. |
| `-H 'Header: value'` | Add a request header. |
| `-v number` | Set output verbosity. |
| `-V` | Display the ApacheBench version. |
| `-h` | Display help. |

Example with a time limit and Keep-Alive:

```bash
ab -t 30 -c 5 -k https://example.com/
```

This runs a test for up to 30 seconds with five concurrent requests and Keep-Alive enabled.

Important: Only test systems you own or have explicit permission to test. Load testing can consume resources or disrupt a service. Start with a small test against your own local development server.

## 7. htdbm — manage DBM password databases

`htdbm` manages password databases in DBM format. It is another authentication-related utility, but it uses a database format rather than the simple text password file commonly created with `htpasswd`.

Check its available options:

```bash
htdbm -h
```

For many simple Apache or Nginx Basic Authentication setups, `htpasswd` is sufficient.

## 8. logresolve — resolve IP addresses in log files

Apache access logs commonly record client IP addresses.

`logresolve` attempts to look up hostnames for IP addresses in a log file.

Example:

```bash
sudo logresolve < /var/log/apache2/access.log > access-resolved.log
```

Meaning:

- Input: Apache access log.
- Output: A new file containing resolved hostnames where lookups succeed.

DNS lookups can be slow, and a reverse lookup may not return a useful hostname. Keep the original log file unchanged.

## 9. rotatelogs — rotate log files

Log rotation prevents log files from growing without control.

`rotatelogs` can be used with Apache's piped logging configuration. For example, an Apache virtual host can use:

```apache
CustomLog "|/usr/bin/rotatelogs /var/log/apache2/access.%Y%m%d.log 86400" combined
```

Meaning:

- `CustomLog`: Configures an access log.
- `rotatelogs`: Receives log entries and writes them to rotating files.
- `%Y%m%d`: Adds the date to the filename.
- `86400`: Rotates the log every 86,400 seconds (24 hours).

The exact executable path can differ. Check it with:

```bash
command -v rotatelogs
```

Apache must have permission to write to the log directory.

## 10. Quick command reference

```bash
# Install the utilities
sudo apt update
sudo apt install apache2-utils

# Check installed commands
command -v htpasswd
command -v ab

# Create the first user and password file
sudo htpasswd -cB /etc/apache2/auth/users.htpasswd alice

# Add another user (do not use -c)
sudo htpasswd -B /etc/apache2/auth/users.htpasswd bob

# Change a user's password
sudo htpasswd -B /etc/apache2/auth/users.htpasswd alice

# Delete a user
sudo htpasswd -D /etc/apache2/auth/users.htpasswd bob

# Verify a user's password
sudo htpasswd -v /etc/apache2/auth/users.htpasswd alice

# Run a small performance test against a permitted target
ab -n 100 -c 10 https://example.com/

# View help
htpasswd -h
ab -h
htdbm -h

# Test Apache configuration
sudo apache2ctl configtest
```

## 11. Important security notes

1. Use bcrypt (`htpasswd -B`) for newly created password files.
2. Do not use `-p`; it stores passwords in plaintext.
3. Do not use `-c` when adding a user to an existing password file.
4. Keep authentication files outside the public web root.
5. Restrict file permissions while allowing the web-server process to read the file.
6. Use HTTPS whenever HTTP Basic Authentication is enabled.
7. Only run performance tests against systems you own or are authorized to test.
8. Protect backups of password files just as carefully as the originals.

## 12. Summary

`apache2-utils` provides useful administrative tools:

- `htpasswd`: Manage users and password files for HTTP Basic Authentication.
- `ab`: Test HTTP server performance.
- `htdbm`: Manage DBM password databases.
- `logresolve`: Resolve IP addresses in log files.
- `rotatelogs`: Rotate log files.

For everyday web-server administration, `htpasswd` is particularly useful when you want to protect a private page, staging website, or internal administration area with a username and password.
