# NGINX AND APACHE ON WINDOWS AND LINUX
## Installation, File Structures, Configuration and Comparison

# 1. Introduction

Nginx and Apache are two popular web servers.

Both can run on Windows and Linux, but their installation methods and directory structures differ.

They can perform similar functions:

- Serve static files.
- Host websites.
- Handle HTTP and HTTPS.
- Configure virtual hosts.
- Work as reverse proxies.
- Support SSL/TLS.
- Connect to backend applications.

However, their configuration structures are different.

This document explains:

1. Nginx on Windows.
2. Apache on Windows.
3. Nginx on Linux.
4. Apache on Linux.
5. How their directories correspond.
6. Which configuration knowledge is transferable.

---

# 2. NGINX ON WINDOWS

## 2.1 Installation

Download Nginx from:

https://nginx.org/en/download.html

Download the Windows ZIP package.

Extract it into:

```text
C:\nginx\
```

The directory structure will look similar to:

```text
C:\nginx\
│
├── conf\
│   ├── nginx.conf
│   ├── mime.types
│   ├── fastcgi_params
│   ├── scgi_params
│   └── uwsgi_params
│
├── contrib\
├── docs\
│
├── html\
│   ├── index.html
│   └── 50x.html
│
├── logs\
│
├── temp\
│
└── nginx.exe
```

The exact directories may vary depending on the release and what has been created during operation.

## 2.2 Understanding the directories

| Directory/file | Purpose |
|---|---|
| nginx.exe | Main Nginx executable |
| conf/ | Main configuration directory |
| nginx.conf | Main configuration file |
| mime.types | Defines MIME types |
| html/ | Default website document root |
| logs/ | Access and error logs |
| temp/ | Temporary files |
| contrib/ | Additional supporting files |
| docs/ | Documentation |

## 2.3 Important configuration file

```text
C:\nginx\conf\nginx.conf
```

This is the main configuration file.

It controls:

- Worker processes.
- HTTP settings.
- Server blocks.
- Location blocks.
- Reverse proxy.
- Load balancing.
- SSL/TLS.

## 2.4 Starting Nginx

Open PowerShell:

```powershell
cd C:\nginx
```

Start:

```powershell
.\nginx.exe
```

Test configuration:

```powershell
.\nginx.exe -t
```

Reload:

```powershell
.\nginx.exe -s reload
```

Stop gracefully:

```powershell
.\nginx.exe -s quit
```

Open:

```text
http://localhost
```

---

# 3. APACHE ON WINDOWS

Apache is also available for Windows.

However, unlike Linux distributions, Apache does not have one universal installation layout on Windows.

The structure depends on how you install it.

A common approach is downloading a Windows Apache binary distribution or using a package distribution that includes Apache.

For this example, we will use:

```text
C:\Apache24\
```

This is a common directory name for Apache 2.4 Windows installations.

## 3.1 Apache Windows directory structure

```text
C:\Apache24\
│
├── bin\
│   ├── httpd.exe
│   ├── httpd.conf
│   ├── apache.exe
│   └── other executables and utilities
│
├── conf\
│   ├── httpd.conf
│   ├── extra\
│   │   ├── httpd-vhosts.conf
│   │   ├── httpd-ssl.conf
│   │   ├── httpd-default.conf
│   │   └── httpd-mpm.conf
│   │
│   ├── mime.types
│   └── original\
│
├── htdocs\
│   ├── index.html
│   └── other website files
│
├── logs\
│   ├── access.log
│   └── error.log
│
├── modules\
│   ├── mod_ssl.so
│   ├── mod_rewrite.so
│   └── other modules
│
├── cgi-bin\
│
└── manual\
```

Some distributions include additional directories or use slightly different layouts.

## 3.2 Understanding Apache Windows directories

### A. bin/

```text
C:\Apache24\bin\
```

Contains executable programs.

Important executable:

```text
httpd.exe
```

This is the Apache HTTP Server executable.

You use it to start Apache, test configurations and manage the server.

Other utilities may include:

- `htpasswd.exe` – manages password files for HTTP Basic Authentication.
- `htdigest.exe` – manages Digest Authentication password files.
- `rotatelogs.exe` – rotates log files.
- `ab.exe` – ApacheBench performance testing utility, when included.

### B. conf/

```text
C:\Apache24\conf\
```

Contains Apache configuration files.

Important file:

```text
httpd.conf
```

This is Apache's main configuration file.

It controls:

- ServerRoot.
- Listen ports.
- DocumentRoot.
- Directory permissions.
- Modules.
- Virtual hosts.
- SSL settings.
- Logging.

### C. conf/extra/

```text
C:\Apache24\conf\extra\
```

Contains additional configuration files.

Common examples:

| File | Purpose |
|---|---|
| httpd-vhosts.conf | Virtual host configuration |
| httpd-ssl.conf | SSL/TLS configuration |
| httpd-default.conf | Default server settings |
| httpd-mpm.conf | Multi-Processing Module settings |

These files are commonly included from `httpd.conf`.

Example:

```apache
Include conf/extra/httpd-vhosts.conf
```

This tells Apache to load the virtual host configuration.

### D. htdocs/

```text
C:\Apache24\htdocs\
```

This is the default website directory.

It corresponds to the Linux Apache document root commonly found at:

```text
/var/www/html/
```

You can place your website files here:

```text
C:\Apache24\htdocs\
│
├── index.html
├── about.html
└── contact.html
```

### E. logs/

```text
C:\Apache24\logs\
```

Contains Apache logs.

Common files:

```text
access.log
error.log
```

**access.log:** Records HTTP requests.

**error.log:** Records server errors and operational messages.

### F. modules/

```text
C:\Apache24\modules\
```

Contains Apache loadable modules.

Examples:

- mod_ssl.so
- mod_rewrite.so
- mod_headers.so
- mod_proxy.so
- mod_proxy_http.so

Modules extend Apache functionality.

You can enable modules through configuration directives.

Example:

```apache
LoadModule rewrite_module modules/mod_rewrite.so
```

Unlike Ubuntu, where you commonly use `a2enmod`, a typical Windows Apache installation does not provide the Debian module-enabling commands.

### G. cgi-bin/

Contains CGI scripts when CGI is configured and used.

---

# 4. CONFIGURING APACHE ON WINDOWS

The main configuration file is:

```text
C:\Apache24\conf\httpd.conf
```

Example:

```apache
ServerRoot "C:/Apache24"

Listen 80

ServerName localhost:80

DocumentRoot "C:/Apache24/htdocs"

<Directory "C:/Apache24/htdocs">
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>

ErrorLog "logs/error.log"

CustomLog "logs/access.log" common
```

Explanation:

| Directive | Meaning |
|---|---|
| ServerRoot | Main Apache installation directory |
| Listen | Port Apache listens on |
| ServerName | Main server identity |
| DocumentRoot | Website directory |
| Directory | Controls access to a filesystem directory |
| Options | Controls directory features |
| AllowOverride | Determines whether .htaccess can override settings |
| Require all granted | Allows access to the directory |
| ErrorLog | Error log location |
| CustomLog | Access log location |

Notice that the configuration syntax is still Apache syntax.

---

# 5. APACHE VIRTUAL HOSTS ON WINDOWS

Virtual hosts allow one Apache server to host multiple websites.

The configuration is commonly placed in:

```text
C:\Apache24\conf\extra\httpd-vhosts.conf
```

First, ensure this line is enabled in `httpd.conf`:

```apache
Include conf/extra/httpd-vhosts.conf
```

Example virtual host:

```apache
<VirtualHost *:80>

    ServerName example.local

    DocumentRoot "C:/Apache24/htdocs/example"

    <Directory "C:/Apache24/htdocs/example">
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog "logs/example-error.log"

    CustomLog "logs/example-access.log" common

</VirtualHost>
```

Create your website directory:

```text
C:\Apache24\htdocs\example\
```

Create an `index.html` file inside it.

For local testing, you can add this to the Windows hosts file:

```text
C:\Windows\System32\drivers\etc\hosts
```

Add:

```text
127.0.0.1 example.local
```

Now you can access:

```text
http://example.local
```

This is local testing. It does not register a public domain.

---

# 6. APACHE ON LINUX (UBUNTU/DEBIAN)

When Apache is installed through APT, Ubuntu uses a more organized configuration structure.

Install Apache:

```bash
sudo apt update
sudo apt install apache2
```

The directory structure commonly looks like this:

```text
/etc/apache2/
│
├── apache2.conf
├── ports.conf
│
├── mods-available/
├── mods-enabled/
│
├── sites-available/
├── sites-enabled/
│
├── conf-available/
├── conf-enabled/
│
└── envvars

/var/www/html/

/var/log/apache2/
│
├── access.log
└── error.log
```

## 6.1 Understanding the directories

### A. /etc/apache2/

Main Apache configuration directory.

### B. apache2.conf

```text
/etc/apache2/apache2.conf
```

This is the main Apache configuration file on Ubuntu/Debian.

It loads other configuration files and controls global server settings.

### C. ports.conf

```text
/etc/apache2/ports.conf
```

Controls the ports Apache listens on.

Example:

```apache
Listen 80

<IfModule ssl_module>
    Listen 443
</IfModule>
```

Port 80 is commonly used for HTTP.

Port 443 is commonly used for HTTPS.

### D. mods-available/

```text
/etc/apache2/mods-available/
```

Contains module configurations that are available to Apache.

Examples:

```text
ssl.conf
ssl.load
rewrite.load
headers.load
proxy.load
proxy_http.load
```

### E. mods-enabled/

```text
/etc/apache2/mods-enabled/
```

Contains symbolic links to enabled module configuration files.

To enable a module:

```bash
sudo a2enmod rewrite
```

To disable:

```bash
sudo a2dismod rewrite
```

### F. sites-available/

```text
/etc/apache2/sites-available/
```

Contains virtual host configuration files that are available.

Example:

```text
000-default.conf
example.conf
api.conf
```

### G. sites-enabled/

```text
/etc/apache2/sites-enabled/
```

Contains symbolic links to virtual host configurations that Apache should load.

Enable a website:

```bash
sudo a2ensite example.conf
```

Disable a website:

```bash
sudo a2dissite example.conf
```

### H. conf-available/ and conf-enabled/

These directories organize additional Apache configuration files that are not necessarily virtual hosts or modules.

Enable an additional configuration:

```bash
sudo a2enconf security
```

Disable it:

```bash
sudo a2disconf security
```

### I. /var/www/html/

Common default website directory.

### J. /var/log/apache2/

Contains Apache logs.

---

# 7. NGINX ON LINUX (UBUNTU/DEBIAN)

Install:

```bash
sudo apt update
sudo apt install nginx
```

Common directory structure:

```text
/etc/nginx/
│
├── nginx.conf
├── mime.types
│
├── modules-available/
├── modules-enabled/
│
├── sites-available/
├── sites-enabled/
│
├── conf-available/
├── conf.d/
│
└── snippets/

/var/www/html/

/var/log/nginx/
│
├── access.log
└── error.log
```

Important directories:

| Directory | Purpose |
|---|---|
| nginx.conf | Main configuration |
| sites-available/ | Available server configurations |
| sites-enabled/ | Enabled server configurations |
| conf.d/ | Additional configuration files |
| snippets/ | Reusable configuration sections |
| modules-available/ | Available module configurations |
| modules-enabled/ | Enabled module configurations |
| /var/www/html/ | Common website root |
| /var/log/nginx/ | Logs |

Enable a site using a symbolic link:

```bash
sudo ln -s /etc/nginx/sites-available/example /etc/nginx/sites-enabled/
```

Test configuration:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

Unlike Apache, Nginx does not normally use `a2ensite` or `a2dismod`.

---

# 8. COMPLETE DIRECTORY COMPARISON

## 8.1 Main configuration files

| Server | Operating system | Main configuration |
|---|---|---|
| Nginx | Windows | C:\nginx\conf\nginx.conf |
| Nginx | Linux | /etc/nginx/nginx.conf |
| Apache | Windows | C:\Apache24\conf\httpd.conf |
| Apache | Linux | /etc/apache2/apache2.conf |

## 8.2 Website document roots

| Server | Operating system | Common document root |
|---|---|---|
| Nginx | Windows | C:\nginx\html\ |
| Nginx | Linux | /var/www/html/ |
| Apache | Windows | C:\Apache24\htdocs\ |
| Apache | Linux | /var/www/html/ |

Remember that document roots are configurable. These are default or common examples, not compulsory paths.

## 8.3 Logs

| Server | Windows | Linux |
|---|---|---|
| Nginx | C:\nginx\logs\ | /var/log/nginx/ |
| Apache | C:\Apache24\logs\ | /var/log/apache2/ |

## 8.4 Executables

| Server | Windows | Linux |
|---|---|---|
| Nginx | nginx.exe | nginx |
| Apache | httpd.exe | apache2 (Ubuntu/Debian) |

## 8.5 Modules

| Server | Windows | Linux Ubuntu/Debian |
|---|---|---|
| Nginx | Depends on build and compiled modules | modules-available/ and modules-enabled/ where packaged |
| Apache | modules/ | mods-available/ and mods-enabled/ |

---

# 9. DO CONFIGURATION DIRECTIVES CHANGE BETWEEN WINDOWS AND LINUX?

This is very important.

The answer is that most directives remain the same, but filesystem paths and some operating-system-specific settings change.

## 9.1 Nginx examples

Linux:

```nginx
server {
    listen 80;
    server_name example.com;

    root /var/www/html;
    index index.html;
}
```

Windows:

```nginx
server {
    listen 80;
    server_name localhost;

    root C:/nginx/html;
    index index.html;
}
```

The following remain the same:

- server
- listen
- server_name
- root
- index
- location
- proxy_pass
- upstream
- try_files
- error_page

## 9.2 Apache examples

Linux:

```apache
<VirtualHost *:80>

    ServerName example.com

    DocumentRoot /var/www/html

    <Directory /var/www/html>
        Require all granted
    </Directory>

</VirtualHost>
```

Windows:

```apache
<VirtualHost *:80>

    ServerName localhost

    DocumentRoot "C:/Apache24/htdocs"

    <Directory "C:/Apache24/htdocs">
        Require all granted
    </Directory>

</VirtualHost>
```

The following remain the same:

- VirtualHost
- ServerName
- ServerAlias
- DocumentRoot
- Directory
- Require
- AllowOverride
- Options
- RewriteRule
- ProxyPass
- ProxyPassReverse

The main difference is the filesystem path.

---

# 10. WINDOWS VS LINUX SERVICE MANAGEMENT

## Nginx

Windows ZIP installation:

```powershell
.\nginx.exe
.\nginx.exe -t
.\nginx.exe -s reload
.\nginx.exe -s quit
```

Linux:

```bash
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl status nginx
```

## Apache

Windows:

```powershell
httpd.exe -t
httpd.exe -k start
httpd.exe -k restart
httpd.exe -k stop
```

Run these commands from the Apache bin directory or provide the full executable path.

Linux:

```bash
sudo systemctl start apache2
sudo systemctl stop apache2
sudo systemctl restart apache2
sudo systemctl reload apache2
sudo systemctl status apache2
```

Note: Windows Apache must be installed and configured as a Windows service for the `-k` service-management commands to work as expected.

---

# 11. IMPORTANT DIFFERENCES BETWEEN NGINX AND APACHE

| Feature | Nginx | Apache |
|---|---|---|
| Main configuration | nginx.conf | httpd.conf / apache2.conf |
| Virtual host concept | server block | VirtualHost |
| URL routing | location | Directory, Location, rewrite rules |
| Reverse proxy | proxy_pass | ProxyPass |
| Load balancing | upstream | mod_proxy_balancer |
| Modules | Often compiled or dynamically loaded | Loadable modules |
| Website root | root | DocumentRoot |
| Access logs | access.log | access.log |
| Error logs | error.log | error.log |
| Main Linux management | systemctl | systemctl |

---

# 12. IMPORTANT: USING NGINX AND APACHE TOGETHER

You can install both Nginx and Apache on the same Linux or Windows machine.

A common architecture is:

```text
                  INTERNET
                     |
                     |
                  NGINX
                Port 80/443
                     |
                     |
             Reverse Proxy
                     |
                     |
                  APACHE
                  Port 8080
                     |
                     |
               Website files
```

Nginx receives incoming HTTP/HTTPS requests and forwards appropriate requests to Apache.

Example Nginx configuration:

```nginx
server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://127.0.0.1:8080;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Apache listens on port 8080:

```apache
Listen 8080

<VirtualHost *:8080>

    ServerName example.com

    DocumentRoot /var/www/html

    <Directory /var/www/html>
        Require all granted
    </Directory>

</VirtualHost>
```

This example uses Linux paths for Apache. On Windows, replace the document root with the appropriate Windows path.

Important: When using Nginx as the public reverse proxy, Apache should normally listen only on localhost or an otherwise protected private interface if it does not need direct public access.

---

# 13. FINAL THINGS TO REMEMBER

1. Nginx uses `nginx.conf` as its main configuration file.
2. Apache uses `httpd.conf` on Windows and commonly `apache2.conf` on Ubuntu/Debian.
3. Nginx uses `server` blocks for websites.
4. Apache uses `VirtualHost` blocks for websites.
5. Nginx uses `proxy_pass` for reverse proxying.
6. Apache uses `ProxyPass` and `ProxyPassReverse`.
7. Apache Ubuntu uses `a2enmod`, `a2dismod`, `a2ensite` and `a2dissite`.
8. These Debian-specific helper commands are not normally available in the Windows ZIP installation.
9. Nginx Windows ZIP installation does not automatically provide the Linux `sites-available` and `sites-enabled` structure.
10. Both servers can run on Windows and Linux.
11. Most configuration directives remain familiar when moving between operating systems.
12. Linux is generally the recommended production environment for both servers, especially for advanced Nginx deployments.

## Official documentation

- Nginx: https://nginx.org/en/docs/
- Nginx Windows: https://nginx.org/en/docs/windows.html
- Apache HTTP Server: https://httpd.apache.org/docs/2.4/
- Apache Windows: https://httpd.apache.org/docs/2.4/platform/windows.html
- Ubuntu Apache: https://ubuntu.com/server/docs/how-to/web-services/install-apache2/
