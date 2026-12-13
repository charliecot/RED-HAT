# NGINX CRASH COURSE – RED HAT LINUX

## 1. What is Nginx?

Nginx (pronounced Engine-X) is a web server that can also function as:

1. A reverse proxy.
2. A load balancer.
3. An HTTP cache.
4. A TLS/HTTPS server.
5. A gateway between clients and application servers.

### What is a web server?

A web server receives HTTP requests from clients, processes them, and returns responses.

For example:

```text
Browser  --->  Nginx  --->  Website files
```

When someone visits:

```text
http://example.com
```

The browser sends an HTTP request to Nginx. Nginx finds the requested resource and returns it.

### What is a reverse proxy?

A reverse proxy receives requests from clients and forwards them to another server.

Example:

```text
Browser
   |
   v
Nginx (Port 80/443)
   |
   v
Django (127.0.0.1:8000)
   |
   v
Database
```

Here:
- Nginx receives public requests.
- Django handles the application logic.
- The database stores application data.

The client communicates with Nginx rather than directly with Django.

---

# PART 1: INSTALLING NGINX

## 2. Understand Linux package repositories

A repository is a location where Linux distributions publish packages.

On Red Hat-based systems, DNF is used to install packages from configured repositories.

Check your operating system:

```bash
cat /etc/os-release
```

Check configured repositories:

```bash
sudo dnf repolist
```

Search for Nginx:

```bash
sudo dnf search nginx
```

Get package information:

```bash
sudo dnf info nginx
```

## 3. Install Nginx from the repository

Install:

```bash
sudo dnf install nginx -y
```

This downloads and installs Nginx and its required dependencies from your configured repositories.

Check the installed package:

```bash
rpm -q nginx
```

Find the package files:

```bash
rpm -ql nginx
```

This command is important because it shows files installed by the Nginx package.

## 4. Start and enable Nginx

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable it to start automatically during boot:

```bash
sudo systemctl enable nginx
```

You can combine both:

```bash
sudo systemctl enable --now nginx
```

Check its status:

```bash
sudo systemctl status nginx
```

Check the version:

```bash
nginx -v
```

Display the version and build options:

```bash
nginx -V
```

---

# PART 2: NGINX DIRECTORY STRUCTURE

## 5. Understand /etc/nginx/

The main Nginx configuration directory on Red Hat-based distributions is:

```text
/etc/nginx/
```

This directory contains the configuration files that control how Nginx behaves.

A typical installation looks like this:

```text
/etc/nginx/
|
|-- nginx.conf
|
|-- conf.d/
|   |
|   |-- example.conf
|
|-- default.d/
|   |
|   |-- php.conf
|
|-- mime.types
|
|-- fastcgi_params
|
|-- fastcgi.conf
|
|-- scgi_params
|
|-- uwsgi_params
|
|-- koi-utf
|
|-- koi-win
|
|-- win-utf
|
|-- charset
|
|-- modules/
    |
    |-- *.conf
```

**Important:** The exact files and directories depend on your Nginx package and distribution version. Some files may not exist in your installation.

Let's understand them individually.

## 6. nginx.conf – The main configuration file

Location:

```text
/etc/nginx/nginx.conf
```

This is the main Nginx configuration file.

It controls global settings and includes other configuration files.

View it:

```bash
sudo cat /etc/nginx/nginx.conf
```

Open it:

```bash
sudo nano /etc/nginx/nginx.conf
```

A typical configuration looks similar to this:

```nginx
user nginx;
worker_processes auto;

error_log /var/log/nginx/error.log;
pid /run/nginx.pid;

include /usr/share/nginx/modules/*.conf;

events {
    worker_connections 1024;
}

http {
    log_format main
        '$remote_addr - $remote_user [$time_local] '
        '"$request" $status $body_bytes_sent '
        '"$http_referer" "$http_user_agent"';

    access_log /var/log/nginx/access.log main;

    sendfile on;
    tcp_nopush on;
    keepalive_timeout 65;
    types_hash_max_size 4096;

    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    include /etc/nginx/conf.d/*.conf;
}
```

### Explanation of each directive

**user nginx;**

```nginx
user nginx;
```

Specifies the user account used by Nginx worker processes.

The master process generally starts with elevated privileges so it can bind to privileged ports and manage workers.

The worker processes normally run as the `nginx` user.

Check the account:

```bash
id nginx
```

**worker_processes auto;**

```nginx
worker_processes auto;
```

Controls the number of worker processes.

`auto` allows Nginx to determine a suitable number based on available CPU cores.

**error_log**

```nginx
error_log /var/log/nginx/error.log;
```

Defines where Nginx writes error messages.

**pid**

```nginx
pid /run/nginx.pid;
```

Stores the process ID of the Nginx master process.

**events**

```nginx
events {
    worker_connections 1024;
}
```

The `events` block controls how Nginx handles connections.

`worker_connections 1024` means each worker process can handle up to 1024 simultaneous connections, subject to operating system and other Nginx limits.

**http**

```nginx
http {
    ...
}
```

Contains HTTP server configuration.

Most website-related configuration belongs inside this block, either directly or in included files.

**include**

```nginx
include /etc/nginx/conf.d/*.conf;
```

Loads configuration files ending in `.conf` from the `conf.d` directory.

The `*` is a wildcard.

It means Nginx reads matching files from that directory.

For example:

```text
/etc/nginx/conf.d/me.org.conf
/etc/nginx/conf.d/api.conf
/etc/nginx/conf.d/blog.conf
```

These files are loaded as part of the HTTP configuration because the include directive appears inside the `http` block.

---

## 7. conf.d/ – Your own website configurations

Location:

```text
/etc/nginx/conf.d/
```

This is where you should normally create separate configuration files for your websites and applications.

For example:

```text
/etc/nginx/conf.d/
|
|-- me.org.conf
|-- api.conf
|-- blog.conf
```

Why use separate files?

Instead of modifying the main `nginx.conf` every time you create a website, you create an independent configuration file.

Create one:

```bash
sudo nano /etc/nginx/conf.d/me.org.conf
```

Example:

```nginx
server {
    listen 80;
    server_name me.org www.me.org;

    root /usr/share/nginx/html/me.org;
    index index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Explanation:

| Directive | Meaning |
|---|---|
| `server` | Defines a virtual server |
| `listen 80` | Listens for HTTP requests on port 80 |
| `server_name` | Specifies the domain names |
| `root` | Website document directory |
| `index` | Default files to look for |
| `location /` | Handles requests beginning with `/` |
| `try_files` | Checks whether the requested file exists |

### What does try_files mean?

```nginx
try_files $uri $uri/ =404;
```

Nginx checks:

1. Does the requested file exist?
2. Does the requested directory exist?
3. If neither exists, return HTTP 404.

For example:

```text
http://me.org/about.html
```

Nginx checks whether:

```text
/usr/share/nginx/html/me.org/about.html
```

exists.

---

## 8. default.d/ – Additional default server configuration

Location:

```text
/etc/nginx/default.d/
```

Some Red Hat package configurations include this directory.

It is commonly used for additional directives included inside a default server block.

For example, a distribution-provided configuration might contain:

```nginx
server {
    listen 80 default_server;
    server_name _;

    include /etc/nginx/default.d/*.conf;
}
```

The files inside `default.d/` are not automatically loaded just because the directory exists.

They must be included by another configuration file.

You should check your actual configuration before placing files there.

For separate websites, prefer:

```text
/etc/nginx/conf.d/
```

---

## 9. mime.types – Understanding file content types

Location:

```text
/etc/nginx/mime.types
```

This file maps file extensions to MIME types.

Example:

```nginx
types {
    text/html                  html htm;
    text/css                   css;
    application/javascript     js;
    application/json           json;
    image/jpeg                 jpeg jpg;
    image/png                  png;
    image/svg+xml              svg;
    application/pdf            pdf;
}
```

### What is a MIME type?

A MIME type tells the browser what kind of content it is receiving.

Examples:

| Extension | MIME type |
|---|---|
| `.html` | `text/html` |
| `.css` | `text/css` |
| `.js` | `application/javascript` |
| `.json` | `application/json` |
| `.png` | `image/png` |
| `.jpg` | `image/jpeg` |
| `.pdf` | `application/pdf` |

In the main configuration:

```nginx
include /etc/nginx/mime.types;
default_type application/octet-stream;
```

The first line loads the MIME mappings.

The second line specifies the default content type when Nginx cannot determine a more specific type.

---

## 10. fastcgi_params and fastcgi.conf

Locations:

```text
/etc/nginx/fastcgi_params
/etc/nginx/fastcgi.conf
```

These files contain parameters passed from Nginx to a FastCGI application server.

FastCGI is a protocol used to communicate with application processes.

A common example is PHP-FPM.

Example architecture:

```text
Browser
   |
   v
Nginx
   |
   v
PHP-FPM
   |
   v
PHP application
```

Example configuration:

```nginx
location ~ \.php$ {
    fastcgi_pass 127.0.0.1:9000;

    fastcgi_index index.php;

    include fastcgi_params;

    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}
```

Explanation:

- `fastcgi_pass`: Specifies the FastCGI server.
- `fastcgi_index`: Defines the default FastCGI index file.
- `include fastcgi_params`: Loads standard FastCGI parameters.
- `SCRIPT_FILENAME`: Passes the full script path to PHP-FPM.

Do not assume PHP-FPM is installed or listening on port 9000. Its actual configuration may use a Unix socket or another address.

The two parameter files may differ between distributions and package versions. Inspect them before choosing which one to include.

---

## 11. scgi_params

Location:

```text
/etc/nginx/scgi_params
```

Contains parameters used when Nginx communicates with an SCGI application server.

SCGI means Simple Common Gateway Interface.

Example:

```nginx
location /application/ {
    scgi_pass 127.0.0.1:9000;
    include scgi_params;
}
```

SCGI is less commonly encountered than FastCGI or HTTP reverse proxying.

---

## 12. uwsgi_params

Location:

```text
/etc/nginx/uwsgi_params
```

Contains parameters used when Nginx communicates with a uWSGI application server.

Example:

```nginx
location / {
    include uwsgi_params;
    uwsgi_pass 127.0.0.1:3031;
}
```

This is commonly associated with Python applications deployed using uWSGI.

Remember:

- `fastcgi_pass` communicates using FastCGI.
- `scgi_pass` communicates using SCGI.
- `uwsgi_pass` communicates using the uWSGI protocol.
- `proxy_pass` communicates with an HTTP upstream server.

For a typical Django application running through Gunicorn, you will usually use `proxy_pass`, not `uwsgi_pass`.

---

## 13. koi-utf, koi-win, win-utf and charset

These are supporting character-set mapping files found in some Nginx packages.

They are related to character encoding conversions, including legacy KOI8 and Windows character encodings.

Most modern websites use UTF-8.

You will not normally need to edit these files when configuring a standard website.

---

## 14. modules configuration

Depending on the package, you may find module configuration files under:

```text
/etc/nginx/modules/
```

or:

```text
/usr/share/nginx/modules/
```

These files may load additional Nginx modules.

For example, a module configuration can contain:

```nginx
load_module modules/ngx_http_image_filter_module.so;
```

The actual module must be installed and its path must be correct.

The main configuration may contain:

```nginx
include /usr/share/nginx/modules/*.conf;
```

This loads matching module configuration files.

Do not add a module directive unless the module is actually installed.

---

# PART 3: OTHER IMPORTANT NGINX DIRECTORIES

## 15. Website files

A common default website directory on Red Hat is:

```text
/usr/share/nginx/html/
```

This is where the default welcome page may be located.

Check:

```bash
ls -la /usr/share/nginx/html/
```

You can create a separate directory:

```bash
sudo mkdir -p /usr/share/nginx/html/me.org
```

Create an index page:

```bash
echo "Welcome to me.org" | sudo tee /usr/share/nginx/html/me.org/index.html
```

You can use another directory, such as:

```text
/var/www/me.org/
```

The important thing is to configure the correct `root` directive and give Nginx the necessary filesystem and SELinux permissions.

## 16. Log files

Location:

```text
/var/log/nginx/
```

Common files:

```text
/var/log/nginx/
|
|-- access.log
|
|-- error.log
```

### access.log

Records HTTP requests received by Nginx.

View:

```bash
sudo tail -f /var/log/nginx/access.log
```

You may see information such as:

- Client IP address.
- Requested URL.
- HTTP method.
- HTTP response status.
- User-agent.

### error.log

Records errors and operational problems.

View:

```bash
sudo tail -f /var/log/nginx/error.log
```

Useful when diagnosing:

- Permission denied.
- Missing files.
- Invalid configuration.
- Failed upstream connections.
- Port binding problems.

## 17. Cache directory

Location commonly used:

```text
/var/cache/nginx/
```

Nginx can use this directory to store cached responses and other temporary data.

The exact contents depend on your configuration.

For example, a reverse proxy cache can be configured with:

```nginx
proxy_cache_path /var/cache/nginx levels=1:2
    keys_zone=my_cache:10m
    max_size=1g
    inactive=60m;
```

This defines a cache named `my_cache`.

Do not configure caching without understanding whether your application responses are safe to cache.

## 18. Runtime files

A common PID location is:

```text
/run/nginx.pid
```

This file contains the master process ID.

It is temporary runtime information and is normally recreated when Nginx starts.

---

# PART 4: CONFIGURATION SYNTAX

## 19. Understand Nginx blocks

Nginx configuration uses directives and blocks.

Example:

```nginx
http {
    server {
        listen 80;

        location / {
            root /usr/share/nginx/html;
        }
    }
}
```

Understand the hierarchy:

```text
main context
    |
    |-- events {}
    |
    |-- http {}
           |
           |-- server {}
                  |
                  |-- location {}
```

### Main context

Global configuration outside other blocks.

Examples:

```nginx
user nginx;
worker_processes auto;
error_log /var/log/nginx/error.log;
```

### Events context

Controls connection processing:

```nginx
events {
    worker_connections 1024;
}
```

### HTTP context

Contains HTTP configuration:

```nginx
http {
    include /etc/nginx/mime.types;
}
```

### Server context

Defines a virtual server:

```nginx
server {
    listen 80;
    server_name me.org;
}
```

### Location context

Defines how Nginx handles particular request paths:

```nginx
location /images/ {
    root /usr/share/nginx/html;
}
```

## 20. Understand the semicolon

Most Nginx directives end with a semicolon.

Correct:

```nginx
listen 80;
server_name me.org;
```

Incorrect:

```nginx
listen 80
server_name me.org
```

Blocks use curly braces:

```nginx
server {
    listen 80;
}
```

A missing semicolon or incorrect brace can prevent Nginx from starting or reloading.

---

# PART 5: CREATE YOUR FIRST WEBSITE

## 21. Create a website configuration

Create the website directory:

```bash
sudo mkdir -p /var/www/me.org
```

Create an HTML page:

```bash
sudo nano /var/www/me.org/index.html
```

Add:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Nginx Website</title>
</head>
<body>
    <h1>Welcome to me.org</h1>
    <p>Nginx is working.</p>
</body>
</html>
```

Create your own configuration:

```bash
sudo nano /etc/nginx/conf.d/me.org.conf
```

Add:

```nginx
server {
    listen 80;
    server_name me.org www.me.org;

    root /var/www/me.org;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/me.org-access.log;
    error_log /var/log/nginx/me.org-error.log;
}
```

## 22. Configure SELinux

On Red Hat, Nginx is subject to SELinux restrictions.

For static website content, assign an appropriate read-only web content type:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/var/www/me.org(/.*)?"
```

Apply the labels:

```bash
sudo restorecon -Rv /var/www/me.org
```

Verify:

```bash
ls -Zd /var/www/me.org
ls -Z /var/www/me.org/index.html
```

The `httpd_sys_content_t` type is commonly used for content served by web server processes, including Nginx under the standard SELinux policy.

Install the SELinux management utilities if needed:

```bash
sudo dnf install policycoreutils-python-utils -y
```

## 23. Configure file permissions

Check:

```bash
namei -l /var/www/me.org/index.html
```

Nginx must be able to traverse the parent directories and read the website files.

For ordinary static content, a common permission setup is:

```bash
sudo chmod 755 /var/www
sudo chmod 755 /var/www/me.org
sudo chmod 644 /var/www/me.org/index.html
```

Do not use `chmod 777`.

## 24. Test the configuration

Before reloading:

```bash
sudo nginx -t
```

Expected output includes:

```text
syntax is ok
test is successful
```

Reload:

```bash
sudo systemctl reload nginx
```

If Nginx is not running, start it:

```bash
sudo systemctl enable --now nginx
```

Allow HTTP through the firewall:

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

Test locally:

```bash
curl -I http://127.0.0.1
```

Test the website using its hostname:

```bash
curl -I -H "Host: me.org" http://127.0.0.1
```

For a public website, DNS must also point to the server.

---

# PART 6: NGINX AS A REVERSE PROXY

## 25. Understand the reverse proxy architecture

Suppose your Django application runs on:

```text
127.0.0.1:8000
```

You want Nginx to receive requests from users and forward them to Django.

Architecture:

```text
Internet
   |
   v
Nginx :80 or :443
   |
   v
Django / Gunicorn :8000
```

Nginx is the public-facing web server.

Gunicorn runs the Django application.

## 26. Create a reverse proxy configuration

Create:

```bash
sudo nano /etc/nginx/conf.d/api.conf
```

Add:

```nginx
server {
    listen 80;
    server_name api.me.org;

    location / {
        proxy_pass http://127.0.0.1:8000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Explanation

**proxy_pass**

```nginx
proxy_pass http://127.0.0.1:8000;
```

Forwards the request to the Django application.

**proxy_set_header Host $host;**

Passes the original hostname to the application.

**X-Real-IP**

Passes the client's IP address.

**X-Forwarded-For**

Preserves the forwarding chain of client IP addresses.

**X-Forwarded-Proto**

Tells the application whether the original request used HTTP or HTTPS.

The application must be configured to trust forwarded headers only from trusted proxies.

## 27. Test the reverse proxy

Check whether the application is running:

```bash
curl http://127.0.0.1:8000
```

Check Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

Test through Nginx:

```bash
curl -I -H "Host: api.me.org" http://127.0.0.1
```

If Django is not running, Nginx may return:

```text
502 Bad Gateway
```

This normally means Nginx could not successfully communicate with the upstream application.

---

# PART 7: IMPORTANT NGINX COMMANDS

## 28. Service management

Start:

```bash
sudo systemctl start nginx
```

Stop:

```bash
sudo systemctl stop nginx
```

Restart:

```bash
sudo systemctl restart nginx
```

Reload:

```bash
sudo systemctl reload nginx
```

Enable at boot:

```bash
sudo systemctl enable nginx
```

Disable at boot:

```bash
sudo systemctl disable nginx
```

Check status:

```bash
sudo systemctl status nginx
```

### Restart versus reload

- `restart` stops and starts the service.
- `reload` asks Nginx to reload its configuration without a full service restart.

Always test the configuration before reloading:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

## 29. Configuration inspection

Test configuration:

```bash
sudo nginx -t
```

Display the complete configuration, including included files:

```bash
sudo nginx -T
```

Display version:

```bash
nginx -v
```

Display build information:

```bash
nginx -V
```

Find installed package files:

```bash
rpm -ql nginx
```

Find Nginx processes:

```bash
ps aux | grep nginx
```

Check listening ports:

```bash
sudo ss -tulnp | grep nginx
```

View logs:

```bash
sudo journalctl -u nginx
```

Follow logs:

```bash
sudo journalctl -u nginx -f
```

---

# PART 8: TROUBLESHOOTING

## 30. Nginx fails to start

Check:

```bash
sudo systemctl status nginx
sudo journalctl -u nginx -xe
```

Test the configuration:

```bash
sudo nginx -t
```

Common causes:
- Missing semicolon.
- Missing closing brace.
- Invalid directive.
- Incorrect file path.
- Port already in use.
- Missing SSL certificate.

## 31. Address already in use

Check port 80:

```bash
sudo ss -tulnp | grep ':80'
```

Check port 443:

```bash
sudo ss -tulnp | grep ':443'
```

If Apache is already listening on the same address and port, Nginx may fail to bind to that port.

You must decide which service should listen publicly, or configure them to use different ports.

## 32. Permission denied

Check file permissions:

```bash
namei -l /var/www/me.org/index.html
```

Check SELinux:

```bash
getenforce
```

Check recent SELinux denials:

```bash
sudo ausearch -m AVC -ts recent
```

Inspect file labels:

```bash
ls -Z /var/www/me.org
```

Restore expected labels:

```bash
sudo restorecon -Rv /var/www/me.org
```

## 33. 404 Not Found

A 404 means the requested resource was not found.

Check:

```bash
sudo nginx -T
```

Verify:
- The `root` directory is correct.
- The requested file exists.
- The `index` directive is correct.
- The `location` configuration is correct.

## 34. 502 Bad Gateway

A 502 often indicates that Nginx could not successfully communicate with the upstream application.

Check whether the application is running:

```bash
sudo ss -tulnp | grep ':8000'
```

Test it:

```bash
curl http://127.0.0.1:8000
```

Read the Nginx error log:

```bash
sudo tail -f /var/log/nginx/error.log
```

---

# PART 9: NGINX AND APACHE COMPARISON

## 35. Important differences

| Feature | Nginx | Apache |
|---|---|---|
| Main configuration | `/etc/nginx/nginx.conf` | `/etc/httpd/conf/httpd.conf` |
| Extra configurations | `/etc/nginx/conf.d/` | `/etc/httpd/conf.d/` |
| Default web root | `/usr/share/nginx/html/` | Commonly `/var/www/html/` |
| Service name | `nginx` | `httpd` |
| Main logs | `/var/log/nginx/` | `/var/log/httpd/` |
| Configuration test | `nginx -t` | `httpd -t` |
| Reload | `systemctl reload nginx` | `systemctl reload httpd` |
| Main package manager | DNF | DNF |

Both can:
- Serve static websites.
- Handle HTTPS.
- Act as reverse proxies.
- Use virtual hosts.
- Work with SELinux.
- Use firewalld.

You can run both on the same machine, but they cannot normally bind to the same IP address and port simultaneously.

---

# PART 10: PRACTICAL LEARNING EXERCISE

## 36. Your Nginx practice checklist

Perform these tasks in order:

- [ ] Check your Linux distribution.
- [ ] Check configured DNF repositories.
- [ ] Install Nginx.
- [ ] Find the installed Nginx files using `rpm -ql nginx`.
- [ ] Start and enable Nginx.
- [ ] Inspect `/etc/nginx/nginx.conf`.
- [ ] Inspect `/etc/nginx/conf.d/`.
- [ ] Create `/var/www/me.org/`.
- [ ] Create an `index.html` file.
- [ ] Create `/etc/nginx/conf.d/me.org.conf`.
- [ ] Configure SELinux labels.
- [ ] Test using `nginx -t`.
- [ ] Reload Nginx.
- [ ] Test using `curl`.
- [ ] Inspect access and error logs.
- [ ] Configure a reverse proxy to a test application.

## 37. The most important paths to remember

| Path | Purpose |
|---|---|
| `/etc/nginx/nginx.conf` | Main configuration |
| `/etc/nginx/conf.d/` | Separate website and application configurations |
| `/etc/nginx/default.d/` | Additional directives for default server configurations, if included |
| `/etc/nginx/mime.types` | File extension to MIME type mappings |
| `/etc/nginx/fastcgi_params` | FastCGI parameters |
| `/etc/nginx/fastcgi.conf` | Additional FastCGI configuration |
| `/etc/nginx/scgi_params` | SCGI parameters |
| `/etc/nginx/uwsgi_params` | uWSGI parameters |
| `/usr/share/nginx/html/` | Common default website directory |
| `/var/log/nginx/` | Nginx logs |
| `/var/cache/nginx/` | Cache and temporary data |
| `/run/nginx.pid` | Master process ID file |

**Final concept:** Keep the main `nginx.conf` for global settings. Put individual websites and reverse proxy configurations in separate files under `/etc/nginx/conf.d/`. This keeps your configuration organized and makes it easier to manage multiple websites.
