# APACHE HTTP SERVER UTILITIES ON WINDOWS
## Understanding and Using Apache Command-Line Tools

# 1. Introduction

Apache HTTP Server comes with several command-line utilities that help administrators manage, secure, troubleshoot and test their web servers.

On Windows, these utilities are commonly located inside:

```text
C:\Apache24\bin\
```

To use them from PowerShell:

```powershell
cd C:\Apache24\bin
```

To see the available executable files:

```powershell
Get-ChildItem *.exe
```

Important Apache utilities include:

| Utility | Purpose |
|---|---|
| httpd.exe | Starts Apache and manages its configuration |
| htpasswd.exe | Creates and manages password files |
| htdigest.exe | Manages HTTP Digest Authentication password files |
| ab.exe | ApacheBench: tests HTTP server performance |
| rotatelogs.exe | Rotates log files automatically |
| httxt2dbm.exe | Converts text files into DBM databases |

---

# 2. HTTPD.EXE – Apache Server Utility

Location:

```text
C:\Apache24\bin\httpd.exe
```

This is the main Apache HTTP Server executable.

It is responsible for running the web server and processing configuration instructions.

## 2.1 Display help

```powershell
.\httpd.exe -h
```

## 2.2 Test configuration

```powershell
.\httpd.exe -t
```

Checks whether your Apache configuration contains syntax errors.

Expected output:

```text
Syntax OK
```

This is important before restarting Apache.

## 2.3 Display compiled settings

```powershell
.\httpd.exe -V
```

Displays build information and important compiled settings, such as:

- Server version.
- Server architecture.
- Server MPM.
- ServerRoot defaults.
- Default configuration file location.

## 2.4 Display loaded modules

```powershell
.\httpd.exe -M
```

Shows the Apache modules loaded by the configuration.

Examples:

```text
core_module
http_module
so_module
ssl_module
rewrite_module
headers_module
```

This helps you check whether a module is available and loaded.

## 2.5 Display virtual hosts

```powershell
.\httpd.exe -S
```

Displays the configured virtual hosts.

Useful when hosting multiple websites.

## 2.6 Display configuration directives

```powershell
.\httpd.exe -L
```

Displays available configuration directives and their descriptions.

## 2.7 Start Apache

```powershell
.\httpd.exe -k start
```

Starts Apache if it has been installed and configured as a Windows service.

For a ZIP installation without a registered service, you can start it directly:

```powershell
.\httpd.exe
```

## 2.8 Stop Apache

For a Windows service:

```powershell
.\httpd.exe -k stop
```

## 2.9 Restart Apache

```powershell
.\httpd.exe -k restart
```

## 2.10 Reload configuration

Apache does not have a separate universal `reload` command like Nginx's reload signal. On Windows, a graceful restart can be requested with:

```powershell
.\httpd.exe -k restart -n "Apache2.4"
```

The service name must match your installation.

---

# 3. HTPASSWD.EXE – Password File Management

Location:

```text
C:\Apache24\bin\htpasswd.exe
```

`htpasswd` manages username and password files used by Apache's Basic Authentication.

It allows you to protect a website directory so visitors must authenticate before accessing it.

For example:

```text
Website
   |
   v
Authentication required
   |
   v
Username and password
   |
   v
Access granted
```

## 3.1 Display help

```powershell
.\htpasswd.exe -h
```

## 3.2 Create a password file

```powershell
.\htpasswd.exe -c -B C:\Apache24\conf\.htpasswd charles
```

Explanation:

| Option | Meaning |
|---|---|
| -c | Create a new password file |
| -B | Use bcrypt password hashing |
| C:\Apache24\conf\.htpasswd | Password file location |
| charles | Username |

Apache prompts you to enter and confirm the password.

**Important:** The `-c` option creates or overwrites the password file. Do not use it when adding another user to an existing file.

## 3.3 Add another user

```powershell
.\htpasswd.exe -B C:\Apache24\conf\.htpasswd john
```

Notice that we removed `-c`.

This adds John to the existing password file.

## 3.4 Display the password file

```powershell
Get-Content C:\Apache24\conf\.htpasswd
```

You will see usernames and password hashes, not the original plaintext passwords.

## 3.5 Verify a password

```powershell
.\htpasswd.exe -v C:\Apache24\conf\.htpasswd charles
```

Apache prompts you to enter the password and checks whether it matches.

## 3.6 Delete a user

```powershell
.\htpasswd.exe -D C:\Apache24\conf\.htpasswd john
```

This removes John from the password file.

## 3.7 Display a password hash without saving it

```powershell
.\htpasswd.exe -n -B charles
```

The resulting username and hash are printed to the terminal.

## 3.8 Important htpasswd options

| Option | Meaning |
|---|---|
| -c | Create a new password file |
| -b | Read password from command line |
| -B | Use bcrypt |
| -C | Set bcrypt cost |
| -n | Display result instead of writing to a file |
| -D | Delete a user |
| -v | Verify a user's password |
| -i | Read password from standard input |
| -m | Use MD5-based password hashing |
| -s | Use SHA-1 hashing |
| -d | Use traditional CRYPT hashing |
| -p | Store plaintext passwords (not recommended) |
| -h | Display help |

For modern installations, prefer bcrypt with `-B`.

Avoid plaintext passwords with `-p`, and avoid passing real passwords using `-b` because command history and process information can expose them.

---

# 4. USING HTPASSWD TO PROTECT A WEBSITE

Creating a password file alone does not protect your website.

You must configure Apache to use that file.

Suppose you have:

```text
C:\Apache24\htdocs\private\
```

Create an `index.html` inside it.

In your Apache configuration, add:

```apache
<Directory "C:/Apache24/htdocs/private">

    AuthType Basic

    AuthName "Private Area"

    AuthUserFile "C:/Apache24/conf/.htpasswd"

    Require valid-user

</Directory>
```

Explanation:

| Directive | Meaning |
|---|---|
| AuthType Basic | Enables HTTP Basic Authentication |
| AuthName | Defines the authentication realm shown to users |
| AuthUserFile | Specifies the password file |
| Require valid-user | Allows authenticated users |

Ensure the authentication modules are loaded:

```apache
LoadModule auth_basic_module modules/mod_auth_basic.so
LoadModule authn_file_module modules/mod_authn_file.so
LoadModule authz_user_module modules/mod_authz_user.so
```

Test:

```powershell
.\httpd.exe -t
```

Restart Apache.

Visit:

```text
http://localhost/private/
```

Your browser should request a username and password.

**Security warning:** Basic Authentication encodes credentials using Base64; it does not encrypt them. Always use HTTPS when protecting real credentials. Keep `.htpasswd` outside your publicly accessible document root.

---

# 5. HTDIGEST.EXE – HTTP Digest Authentication

Location:

```text
C:\Apache24\bin\htdigest.exe
```

This utility manages password files used by Apache's HTTP Digest Authentication.

Digest Authentication is a challenge-response authentication mechanism.

Unlike Basic Authentication, it does not send the password directly as a Base64-encoded username/password pair.

However, Digest Authentication is an older mechanism and should not be treated as a replacement for HTTPS.

## 5.1 Display help

```powershell
.\htdigest.exe -h
```

## 5.2 Create a Digest password file

```powershell
.\htdigest.exe -c C:\Apache24\conf\.htdigest "Private Area" charles
```

Explanation:

- `-c`: Create the password file.
- `.htdigest`: Password file location.
- `Private Area`: Authentication realm.
- `charles`: Username.

You will be prompted for a password.

## 5.3 Add another user

```powershell
.\htdigest.exe C:\Apache24\conf\.htdigest "Private Area" john
```

Do not use `-c` when adding users to an existing file.

## 5.4 Important options

| Option | Meaning |
|---|---|
| -c | Create a new password file |
| -h | Display help |

Unlike `htpasswd`, `htdigest` does not provide the same set of verification and deletion options.

## 5.5 Configure Apache

Example:

```apache
<Directory "C:/Apache24/htdocs/private">

    AuthType Digest

    AuthName "Private Area"

    AuthDigestProvider file

    AuthUserFile "C:/Apache24/conf/.htdigest"

    Require valid-user

</Directory>
```

Ensure the required modules are loaded:

```apache
LoadModule auth_digest_module modules/mod_auth_digest.so
LoadModule authn_file_module modules/mod_authn_file.so
LoadModule authz_user_module modules/mod_authz_user.so
```

Note: Digest Authentication support and browser compatibility are more limited than modern HTTPS-based Basic Authentication.

For most practical deployments, use HTTPS with Basic Authentication or a stronger application authentication system.

---

# 6. AB.EXE – APACHE BENCH

Location:

```text
C:\Apache24\bin\ab.exe
```

ApacheBench is a command-line tool used to test the performance of HTTP servers.

It sends multiple HTTP requests and reports performance measurements.

You can use it to test:

- Apache.
- Nginx.
- Django applications.
- FastAPI applications.
- Other HTTP servers.

It is not restricted to testing Apache.

## 6.1 Display help

```powershell
.\ab.exe -h
```

## 6.2 Test a website

```powershell
.\ab.exe -n 100 http://localhost/
```

Explanation:

- `-n 100`: Send 100 requests.
- URL: The website being tested.

## 6.3 Test with concurrent requests

```powershell
.\ab.exe -n 1000 -c 10 http://localhost/
```

Explanation:

| Option | Meaning |
|---|---|
| -n | Total number of requests |
| -c | Number of concurrent requests |

In this example:

- Total requests: 1,000.
- Concurrent requests: 10.

## 6.4 Use a longer test

```powershell
.\ab.exe -n 5000 -c 50 http://localhost/
```

This sends 5,000 requests with up to 50 concurrent requests.

## 6.5 Important output measurements

ApacheBench reports information such as:

| Measurement | Meaning |
|---|---|
| Requests per second | Number of requests completed per second |
| Time per request | Average request time |
| Transfer rate | Data transferred per second |
| Failed requests | Requests that failed |
| Complete requests | Requests completed successfully |
| Percentage served within a certain time | Response-time distribution |

## 6.6 Other useful options

| Option | Meaning |
|---|---|
| -n | Number of requests |
| -c | Concurrency level |
| -t | Maximum time for the test |
| -k | Enable HTTP Keep-Alive |
| -p | POST data file |
| -T | Content type for POST/PUT |
| -H | Add a custom HTTP header |
| -i | Use HEAD instead of GET |
| -v | Verbosity level |
| -h | Display help |

Example with Keep-Alive:

```powershell
.\ab.exe -n 1000 -c 20 -k http://localhost/
```

**Important:** Benchmarking results depend on hardware, network conditions, application processing and server configuration. Do not perform aggressive tests against servers you do not own or have permission to test.

---

# 7. ROTATELOGS.EXE – LOG ROTATION

Location:

```text
C:\Apache24\bin\rotatelogs.exe
```

Apache produces logs as users access your websites.

Over time, these files can become very large.

Log rotation allows you to divide logs into separate files based on time or size.

For example:

```text
access.log
access-2026-12-15.log
access-2026-12-16.log
access-2026-12-17.log
```

This makes log management easier.

## 7.1 Display help

```powershell
.\rotatelogs.exe -h
```

## 7.2 Understand how it works

Apache can send its log output to `rotatelogs.exe`.

Example Apache configuration:

```apache
CustomLog "|C:/Apache24/bin/rotatelogs.exe C:/Apache24/logs/access-%Y-%m-%d.log 86400" common
```

Explanation:

| Part | Meaning |
|---|---|
| `|` | Pipes log output to another program |
| `rotatelogs.exe` | Log rotation utility |
| `access-%Y-%m-%d.log` | Log filename pattern |
| `86400` | Rotation interval in seconds |
| `common` | Apache common log format |

86400 seconds = 24 hours.

This creates daily log files.

## 7.3 Error log rotation

```apache
ErrorLog "|C:/Apache24/bin/rotatelogs.exe C:/Apache24/logs/error-%Y-%m-%d.log 86400"
```

## 7.4 Rotate by file size

For example:

```apache
CustomLog "|C:/Apache24/bin/rotatelogs.exe C:/Apache24/logs/access.log 10M" common
```

This rotates the log when it reaches approximately 10 MB.

Consult `rotatelogs.exe -h` for the exact options supported by your build.

**Important:** Do not configure the same log file for both ordinary direct logging and piped rotation. Configure one logging method for each log stream.

---

# 8. HTTXT2DBM.EXE – TEXT TO DBM CONVERSION

Location:

```text
C:\Apache24\bin\httxt2dbm.exe
```

This utility converts a text file containing key-value pairs into a DBM database.

DBM is a database format used for storing key-value information.

Apache can use DBM files in certain authentication and mapping configurations.

## 8.1 Display help

```powershell
.\httxt2dbm.exe -h
```

## 8.2 Create a text file

For example, create:

```text
C:\Apache24\conf\users.txt
```

Contents:

```text
charles:admin
john:editor
mary:viewer
```

This represents key-value pairs.

## 8.3 Convert the text file

```powershell
.\httxt2dbm.exe -i C:\Apache24\conf\users.txt -o C:\Apache24\conf\users
```

Explanation:

| Option | Meaning |
|---|---|
| -i | Input text file |
| -o | Output DBM database base name |
| -f | Select DBM database format, if supported by the build |
| -v | Verbose output |
| -V | Display version information |
| -h | Display help |

The actual output filename or filenames depend on the DBM backend.

This utility is not a replacement for `htpasswd`. It is useful when Apache configurations require DBM-based key-value storage.

---

# 9. QUICK REFERENCE – ALL UTILITIES

| Utility | Help command | Main purpose |
|---|---|---|
| httpd.exe | `.\httpd.exe -h` | Apache server management |
| htpasswd.exe | `.\htpasswd.exe -h` | Password file management |
| htdigest.exe | `.\htdigest.exe -h` | Digest password management |
| ab.exe | `.\ab.exe -h` | HTTP performance testing |
| rotatelogs.exe | `.\rotatelogs.exe -h` | Log rotation |
| httxt2dbm.exe | `.\httxt2dbm.exe -h` | Text-to-DBM conversion |

# 10. IMPORTANT SECURITY PRACTICES

1. Use bcrypt (`-B`) when creating new `htpasswd` password entries.
2. Never store plaintext passwords in password files.
3. Do not place password files inside publicly accessible website directories.
4. Protect authentication traffic with HTTPS.
5. Keep Apache updated.
6. Disable unnecessary modules.
7. Monitor access and error logs.
8. Rotate logs to prevent uncontrolled growth.
9. Test Apache configuration before restarting.
10. Avoid aggressive performance testing against servers without permission.

# 11. PRACTICAL LEARNING EXERCISE

Use the following exercises to practise the utilities.

## Exercise 1: Apache configuration

```powershell
.\httpd.exe -t
.\httpd.exe -M
.\httpd.exe -S
.\httpd.exe -V
```

Identify your loaded modules, virtual hosts and Apache build information.

## Exercise 2: Password management

Create a password file:

```powershell
.\htpasswd.exe -c -B C:\Apache24\conf\.htpasswd charles
```

Add another user:

```powershell
.\htpasswd.exe -B C:\Apache24\conf\.htpasswd john
```

Verify the password:

```powershell
.\htpasswd.exe -v C:\Apache24\conf\.htpasswd charles
```

Delete a user:

```powershell
.\htpasswd.exe -D C:\Apache24\conf\.htpasswd john
```

## Exercise 3: Performance testing

```powershell
.\ab.exe -n 1000 -c 10 http://localhost/
```

Study the requests-per-second and response-time measurements.

## Exercise 4: Log rotation

Configure Apache to use `rotatelogs.exe` and observe how it creates separate log files.

## Exercise 5: Digest Authentication

Create a Digest password file with `htdigest.exe` and configure a protected directory.

---

# 12. FINAL SUMMARY

Apache utilities are additional administrative tools that make it easier to manage a web server.

The most important tools to understand first are:

- `httpd.exe`: Server management and configuration testing.
- `htpasswd.exe`: Protecting directories with username and password authentication.
- `ab.exe`: Testing HTTP performance.
- `rotatelogs.exe`: Managing log files.

The other utilities are useful for more specialized tasks.

Official documentation:

- Apache HTTP Server: https://httpd.apache.org/docs/2.4/
- htpasswd: https://httpd.apache.org/docs/2.4/programs/htpasswd.html
- htdigest: https://httpd.apache.org/docs/2.4/programs/htdigest.html
- ApacheBench: https://httpd.apache.org/docs/2.4/programs/ab.html
- rotatelogs: https://httpd.apache.org/docs/2.4/programs/rotatelogs.html
- httxt2dbm: https://httpd.apache.org/docs/2.4/programs/httxt2dbm.html
