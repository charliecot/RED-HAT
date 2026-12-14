# NGINX SECURITY HARDENING — COMPLETE REFERENCE GUIDE

**Operating System:** Ubuntu Server / Debian  
**Web Server:** Nginx  
**Example Domain:** `me.org`  
**Configuration Directory:** `/etc/nginx/`

---

# TABLE OF CONTENTS

1. Understanding Nginx Security
2. Security Configuration Locations
3. Hiding Nginx Version Information
4. HTTPS and TLS Security
5. Access Control Using IP Addresses
6. Authentication Using Basic Authentication
7. Restricting HTTP Methods
8. Rate Limiting
9. Connection Limiting
10. Request Size Restrictions
11. Timeout Restrictions
12. Security Headers
13. Protecting Sensitive Files and Directories
14. Protecting the Nginx User and Permissions
15. Reverse Proxy Security
16. Protecting Against Directory Listing
17. Protecting Against Host Header Abuse
18. Logging and Monitoring
19. Fail2ban and Firewall Integration
20. SELinux and AppArmor
21. Complete Nginx Security Configuration
22. Testing Your Security Configuration
23. Important Security Commands

---

# 1. UNDERSTANDING NGINX SECURITY

Nginx is often the first service that receives requests from the internet.

For example:

```text
                INTERNET
                    |
                    |
                 NGINX
                    |
          -------------------
          |                 |
      React Frontend     Django API
          |                 |
          -------------------
                    |
                 Database
```

If Nginx is not properly configured, attackers may attempt to:

- Discover your server software and version.
- Access restricted resources.
- Send excessive requests.
- Exhaust server resources.
- Upload excessively large files.
- Exploit insecure HTTP methods.
- Intercept unencrypted communication.
- Access sensitive files.
- Exploit poorly configured reverse proxies.

Our objective is to reduce these risks.

**Important:** Nginx hardening is one layer of security. It does not replace application security, operating-system security, database security or network security.

---

# 2. SECURITY CONFIGURATION LOCATIONS

On Ubuntu, you can organize your security configurations inside:

```text
/etc/nginx/
│
├── nginx.conf
│
├── conf.d/
│   ├── security.conf
│   ├── rate-limit.conf
│   └── ssl.conf
│
├── sites-available/
│   └── me.org
│
├── sites-enabled/
│   └── me.org -> ../sites-available/me.org
│
└── snippets/
    ├── security-headers.conf
    └── ssl-params.conf
```

You can put reusable security directives in `conf.d/` or `snippets/`.

For example:

```bash
sudo nano /etc/nginx/conf.d/security.conf
```

Remember:

- `conf.d/` is commonly included automatically through `nginx.conf`.
- `snippets/` stores reusable configuration fragments, which you include explicitly.
- `sites-available/` stores website configurations.
- `sites-enabled/` contains enabled website configurations.

Always check where your files are included before creating additional configurations.

---

# 3. HIDING NGINX VERSION INFORMATION

## What is server information disclosure?

When Nginx responds to a request, it may reveal information about the web server.

For example, a response could contain:

```text
Server: nginx/1.24.0
```

An attacker may use this information to identify the software version and investigate whether known vulnerabilities affect it.

Hiding version information reduces unnecessary information disclosure.

## Directive: server_tokens

Open your configuration:

```bash
sudo nano /etc/nginx/nginx.conf
```

Inside the `http {}` block, add:

```nginx
http {
    server_tokens off;

    # Other configurations
}
```

What does it do?

```nginx
server_tokens off;
```

It prevents Nginx from including its version number in certain generated error pages and the Server response header.

Important: It does not necessarily remove the `Server: nginx` header.

Hiding the version is not a substitute for updating Nginx.

Check your version:

```bash
nginx -v
```

Check detailed build information:

```bash
nginx -V
```

---

# 4. HTTPS AND TLS SECURITY

## What is HTTPS?

HTTP sends application data without transport encryption.

HTTPS uses TLS to encrypt communication between the browser and the web server.

Without HTTPS, an attacker positioned to observe unencrypted network traffic may be able to read or modify communication.

TLS provides:

1. Confidentiality — protects data from being read in transit.
2. Integrity — helps detect unauthorized modifications.
3. Authentication — allows the browser to verify the server's identity using its certificate.

## A. Install Certbot

On Ubuntu:

```bash
sudo apt update

sudo apt install certbot python3-certbot-nginx
```

Certbot helps obtain and renew TLS certificates.

## B. Prepare your HTTP virtual host

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name me.org www.me.org;

    root /var/www/me.org;
    index index.html;
}
```

Your domain must resolve to your server, and the required validation method must be reachable.

## C. Obtain the certificate

```bash
sudo certbot --nginx -d me.org -d www.me.org
```

Certbot can configure HTTPS and the HTTP-to-HTTPS redirect.

## D. Understanding the HTTPS configuration

A simplified HTTPS server block:

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name me.org www.me.org;

    ssl_certificate /etc/letsencrypt/live/me.org/fullchain.pem;

    ssl_certificate_key /etc/letsencrypt/live/me.org/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;

    root /var/www/me.org;
    index index.html;
}
```

### Explanation

| Directive | Purpose |
|---|---|
| `listen 443 ssl` | Accept HTTPS connections |
| `ssl_certificate` | Specifies the certificate |
| `ssl_certificate_key` | Specifies the private key |
| `ssl_protocols` | Defines permitted TLS versions |

TLS 1.2 and TLS 1.3 are the recommended protocol versions for a modern deployment.

Do not expose your private key to ordinary users or place it inside your public website directory.

## E. Redirect HTTP to HTTPS

Create an HTTP server block:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name me.org www.me.org;

    return 301 https://$host$request_uri;
}
```

### Understanding 301

`301` means permanent redirect.

`$host` contains the requested host.

`$request_uri` contains the original request URI, including its query string.

For example:

```text
http://me.org/about?id=5
```

becomes:

```text
https://me.org/about?id=5
```

## F. Test certificate renewal

```bash
sudo certbot renew --dry-run
```

This tests the renewal process without actually replacing the certificate.

---

# 5. ACCESS CONTROL USING IP ADDRESSES

Nginx allows you to permit or deny access based on IP addresses.

The directives are:

```nginx
allow;
deny;
```

## A. Allow a particular IP address

Suppose your administration computer has this IP:

```text
192.168.1.10
```

You can restrict access to an administrative location:

```nginx
location /admin/ {
    allow 192.168.1.10;
    deny all;
}
```

Meaning:

- Allow the specified IP.
- Deny everyone else.

## B. Allow an entire subnet

```nginx
location /internal/ {
    allow 192.168.1.0/24;
    deny all;
}
```

This allows clients in the specified subnet.

A `/24` IPv4 subnet commonly represents addresses from:

```text
192.168.1.0 - 192.168.1.255
```

## C. Deny a particular IP address

```nginx
location / {
    deny 203.0.113.10;
    allow all;
}
```

This denies that address and allows other clients.

## D. Important: Order matters

Nginx processes these access rules sequentially.

For example:

```nginx
location /admin/ {
    deny 203.0.113.10;
    allow 192.168.1.10;
    deny all;
}
```

The final `deny all` prevents other clients from accessing the location.

**Important:** IP restrictions are not a replacement for authentication. IP addresses can change, and multiple users can share one public IP.

For public administration endpoints, combine IP restrictions with authentication and HTTPS.

---

# 6. AUTHENTICATION USING BASIC AUTHENTICATION

Authentication verifies the identity of someone trying to access a resource.

Nginx supports HTTP Basic Authentication through the `ngx_http_auth_basic_module`.

Example: You want to protect a private administration page.

## A. Install the password utility

```bash
sudo apt install apache2-utils
```

This package provides the `htpasswd` command.

Despite its name, you can use this utility with Nginx.

## B. Create a password file

```bash
sudo htpasswd -c /etc/nginx/.htpasswd admin
```

You will be prompted to enter a password.

The `-c` option creates a new password file.

Important: Do not use `-c` again when adding more users to an existing file because it recreates the file.

To add another user:

```bash
sudo htpasswd /etc/nginx/.htpasswd user2
```

## C. Configure Nginx

```nginx
location /admin/ {

    auth_basic "Administrator Area";

    auth_basic_user_file /etc/nginx/.htpasswd;

}
```

Now when someone visits:

```text
https://me.org/admin/
```

Nginx requests a username and password.

## D. Understanding the directives

| Directive | Meaning |
|---|---|
| `auth_basic` | Enables HTTP Basic Authentication |
| `auth_basic_user_file` | Specifies the password file |

Important security points:

- Always use HTTPS with Basic Authentication.
- Store the password file outside the website document root.
- Protect the password file with restrictive permissions.
- Basic Authentication does not replace Django or application-level authorization.

Example permissions:

```bash
sudo chown root:www-data /etc/nginx/.htpasswd

sudo chmod 640 /etc/nginx/.htpasswd
```

On Ubuntu, `www-data` is a common web-server group, but verify the actual Nginx worker configuration before choosing ownership.

---

# 7. RESTRICTING HTTP METHODS

HTTP methods define what a client wants to do with a resource.

Common methods:

| Method | Purpose |
|---|---|
| GET | Retrieve information |
| HEAD | Retrieve response headers |
| POST | Submit information |
| PUT | Create or replace a resource |
| PATCH | Partially update a resource |
| DELETE | Delete a resource |
| OPTIONS | Discover supported methods |
| TRACE | Diagnostic method |

Not every application needs every method.

For a static website, you may only need GET and HEAD.

## A. Restrict methods using limit_except

```nginx
location / {
    limit_except GET {
        deny all;
    }

    try_files $uri $uri/ =404;
}
```

This allows GET and HEAD but denies other methods.

Why does HEAD work?

Nginx treats HEAD as permitted when GET is permitted in this context.

## B. Allow GET, HEAD and POST

```nginx
location /api/ {
    limit_except GET POST {
        deny all;
    }

    proxy_pass http://127.0.0.1:8001;
}
```

This allows GET, HEAD and POST.

However, your Django application may require additional methods such as PUT, PATCH and DELETE.

A better example for a Django REST API might be:

```nginx
location /api/ {
    limit_except GET POST PUT PATCH DELETE {
        deny all;
    }

    proxy_pass http://127.0.0.1:8001;
}
```

Only allow the methods your application actually needs.

Important: OPTIONS requests are sometimes necessary for browser CORS preflight requests. If your application needs them, include OPTIONS in the permitted methods and configure CORS appropriately.

---

# 8. RATE LIMITING

Rate limiting controls how frequently a client can send requests.

It helps protect your application from:

- Excessive automated requests.
- Some brute-force attempts.
- Request floods.
- Resource exhaustion caused by high request rates.

Nginx provides:

```nginx
limit_req_zone;
limit_req;
```

## A. Understanding limit_req_zone

This directive defines the rate-limiting zone.

It belongs in the `http {}` context.

Example:

```nginx
http {

    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;

}
```

Explanation:

| Component | Meaning |
|---|---|
| `limit_req_zone` | Creates a request-limiting zone |
| `$binary_remote_addr` | Identifies the client by IP |
| `zone=api_limit:10m` | Creates a shared memory zone named api_limit |
| `rate=5r/s` | Sets a processing rate of 5 requests per second |

The zone stores request-rate information.

## B. Apply the rate limit

Inside your server configuration:

```nginx
location /api/ {

    limit_req zone=api_limit;

    proxy_pass http://127.0.0.1:8001;

}
```

Now Nginx applies the configured request rate to this API location.

## C. Understanding burst

A real user may send several requests close together.

For example, loading a web page may trigger multiple API requests.

You can allow a burst:

```nginx
location /api/ {

    limit_req zone=api_limit burst=10;

    proxy_pass http://127.0.0.1:8001;

}
```

`burst=10` allows a limited number of excess requests to be queued for processing.

## D. Understanding nodelay

```nginx
location /api/ {

    limit_req zone=api_limit burst=10 nodelay;

    proxy_pass http://127.0.0.1:8001;

}
```

`nodelay` allows requests within the burst allowance to be processed immediately rather than delayed.

Requests beyond the configured allowance are rejected.

## E. Change the rejection status

By default, excessive requests can receive HTTP 503.

You can configure:

```nginx
limit_req_status 429;
```

429 means:

```text
Too Many Requests
```

A complete example:

```nginx
http {

    limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;

    server {

        listen 443 ssl;
        server_name me.org;

        location /api/ {

            limit_req zone=api_limit burst=10 nodelay;

            limit_req_status 429;

            proxy_pass http://127.0.0.1:8001;

        }

    }

}
```

**Important:** Rate limiting is not a complete DDoS protection solution. Large distributed attacks may involve many different IP addresses.

Also, avoid excessively restrictive limits because users behind the same NAT address may share one rate-limit identity.

---

# 9. CONNECTION LIMITING

Rate limiting and connection limiting are different.

- Rate limiting controls how frequently requests are processed.
- Connection limiting controls how many requests/connections are active simultaneously for a particular key.

Nginx provides:

```nginx
limit_conn_zone;
limit_conn;
```

## A. Define the connection zone

Inside `http {}`:

```nginx
http {

    limit_conn_zone $binary_remote_addr zone=conn_limit:10m;

}
```

This creates a shared memory zone for tracking concurrent connections by client IP.

## B. Apply the limit

```nginx
server {

    listen 443 ssl;
    server_name me.org;

    limit_conn conn_limit 10;

}
```

This limits the number of counted concurrent requests for each client key.

Important: Modern HTTP/2 and HTTP/3 clients can send multiple concurrent requests over a connection. Nginx's connection-limiting module counts requests in progress, not simply the number of TCP sockets.

## C. Protect downloads

```nginx
location /downloads/ {

    limit_conn conn_limit 2;

    limit_rate 100k;

}
```

This limits concurrent requests and the response transmission rate in this location.

`limit_rate 100k` limits response transmission to approximately 100 kilobytes per second per request.

---

# 10. REQUEST SIZE RESTRICTIONS

Attackers or malfunctioning clients may send extremely large request bodies.

You can restrict their size using:

```nginx
client_max_body_size;
```

Example:

```nginx
server {

    client_max_body_size 10M;

}
```

This limits the maximum accepted request body size to 10 MB.

If the request body exceeds the limit, Nginx returns:

```text
413 Content Too Large
```

## Different limits for different locations

Suppose your Django application has an upload endpoint.

```nginx
server {

    client_max_body_size 10M;

    location /api/uploads/ {
        client_max_body_size 50M;

        proxy_pass http://127.0.0.1:8001;
    }

}
```

Here:

- General requests have a 10 MB limit.
- Upload requests have a 50 MB limit.

The application must also enforce its own upload restrictions.

---

# 11. TIMEOUT RESTRICTIONS

Timeouts help prevent clients from holding server resources unnecessarily.

Important directives:

```nginx
client_header_timeout;
client_body_timeout;
send_timeout;
keepalive_timeout;
```

## A. client_header_timeout

Controls how long Nginx waits to receive the complete request header from a client.

Example:

```nginx
client_header_timeout 10s;
```

## B. client_body_timeout

Controls the time between successive reads of the client request body.

Example:

```nginx
client_body_timeout 15s;
```

## C. send_timeout

Controls the time between successive writes of a response to the client.

Example:

```nginx
send_timeout 15s;
```

## D. keepalive_timeout

Controls how long an idle keep-alive client connection remains open.

Example:

```nginx
keepalive_timeout 30s;
```

## Complete example

Inside `http {}`:

```nginx
http {

    client_header_timeout 10s;

    client_body_timeout 15s;

    send_timeout 15s;

    keepalive_timeout 30s;

}
```

Important:

These timeout directives do not all measure the total duration of a request. Some measure inactivity between read or write operations.

Choose values according to your application. File uploads, slow connections and long-running API operations may need different settings.

---

# 12. SECURITY HEADERS

Security headers provide additional browser-side protections.

Nginx can add response headers using:

```nginx
add_header;
```

## A. X-Content-Type-Options

```nginx
add_header X-Content-Type-Options "nosniff" always;
```

This tells browsers not to guess content types through MIME sniffing.

## B. X-Frame-Options

```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
```

This helps prevent other websites from embedding your pages in frames.

It can help reduce clickjacking risks.

For more flexible control, use the CSP `frame-ancestors` directive.

## C. Referrer-Policy

```nginx
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
```

Controls how much referrer information browsers send when navigating to other websites.

## D. Strict-Transport-Security (HSTS)

```nginx
add_header Strict-Transport-Security "max-age=31536000" always;
```

HSTS tells browsers to use HTTPS for future visits during the specified period.

Important:

- Enable HSTS only after HTTPS works correctly.
- Do not apply it to an HTTP-only website.
- Understand the consequences before enabling `includeSubDomains` or `preload`.

## E. Content-Security-Policy (CSP)

CSP controls which sources the browser is permitted to load resources from.

Example:

```nginx
add_header Content-Security-Policy "default-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'self'" always;
```

This is a starting example, not a universal policy.

A React application may require additional sources for scripts, fonts, APIs and images.

A restrictive CSP can break an application if it does not match its actual resource requirements.

Test CSP using report-only mode before enforcing a complex policy.

## F. Permissions-Policy

```nginx
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
```

This disables access to those browser features for the page.

Only disable features your application does not need.

## G. Complete security header example

```nginx
server {

    add_header X-Content-Type-Options "nosniff" always;

    add_header X-Frame-Options "SAMEORIGIN" always;

    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    add_header Strict-Transport-Security "max-age=31536000" always;

    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;

}
```

Add CSP separately after designing and testing the policy for your application.

**Important:** Nginx's `add_header` inheritance has special rules. A lower-level location containing its own `add_header` directives may not inherit the parent-level headers as expected. Verify the final response headers for every relevant location.

---

# 13. PROTECTING SENSITIVE FILES AND DIRECTORIES

Websites sometimes contain files that should never be publicly accessible.

Examples:

```text
.env
.git/
.git/config
.htpasswd
config.php
backup.sql
database.sql
```

These files may contain:

- Database passwords.
- Secret keys.
- Application configuration.
- Source code history.
- Backup information.

## A. Block hidden files

In a server block:

```nginx
location ~ /\.(?!well-known).* {
    deny all;
}
```

This blocks hidden paths such as:

```text
/.env
/.git/config
/.htpasswd
```

The negative lookahead allows paths beginning with `/.well-known/`, which are sometimes used for legitimate certificate and security-related resources.

## B. Protect backup and configuration files

```nginx
location ~* \.(env|ini|log|sql|bak|old|swp)$ {
    deny all;
}
```

This blocks matching file extensions.

## C. Protect Git directories

```nginx
location ~ /\.git {
    deny all;
}
```

The hidden-file rule already blocks `.git` paths, so avoid unnecessary duplicate rules.

## D. Protect password files

Never place your Nginx password file inside:

```text
/var/www/me.org/
```

Instead, keep it outside the document root:

```text
/etc/nginx/.htpasswd
```

Remember: Blocking requests through Nginx is not a substitute for protecting sensitive files with correct Linux filesystem permissions.

---

# 14. PROTECTING THE NGINX USER AND PERMISSIONS

Nginx uses a master process and worker processes.

On Ubuntu, workers commonly run as:

```text
www-data
```

Check the configured user:

```bash
grep -n 'user' /etc/nginx/nginx.conf
```

Check running processes:

```bash
ps aux | grep nginx
```

## A. Why does the Nginx user matter?

If the web server runs with excessive permissions, a vulnerability may have a greater impact.

The web server should not normally need root access to read ordinary website content or write to the entire filesystem.

## B. Set website ownership and permissions

Example:

```bash
sudo chown -R root:www-data /var/www/me.org
```

Set directory permissions:

```bash
sudo find /var/www/me.org -type d -exec chmod 755 {} \;
```

Set file permissions:

```bash
sudo find /var/www/me.org -type f -exec chmod 644 {} \;
```

This gives:

- Root ownership of the website files.
- Group read access for `www-data`.
- Directory traversal permission.
- No ordinary web-server write permission.

If your application needs uploads, use a separate upload directory with carefully restricted ownership and permissions.

For example:

```text
/var/www/me.org/
├── public/
└── uploads/
```

Do not give the Nginx worker write access to your entire website simply because one directory needs uploads.

---

# 15. REVERSE PROXY SECURITY

When Nginx forwards requests to Django or another backend, you must configure proxy headers correctly.

Example:

```nginx
location /api/ {

    proxy_pass http://127.0.0.1:8001;

    proxy_set_header Host $host;

    proxy_set_header X-Real-IP $remote_addr;

    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

    proxy_set_header X-Forwarded-Proto $scheme;

}
```

## Understanding the headers

| Header | Purpose |
|---|---|
| `Host` | Original requested hostname |
| `X-Real-IP` | Client IP as seen by Nginx |
| `X-Forwarded-For` | Forwarded client/proxy address chain |
| `X-Forwarded-Proto` | Original request scheme |

## Important security considerations

1. Do not expose Gunicorn directly to the public internet.
2. Bind Gunicorn to localhost or a protected Unix socket where appropriate.
3. Do not blindly trust forwarded headers from arbitrary clients.
4. Configure Django's trusted proxy settings correctly.
5. Configure `ALLOWED_HOSTS` in Django.
6. Use HTTPS between Nginx and the backend when communication crosses an untrusted network.

For a local backend:

```bash
gunicorn myproject.wsgi:application --bind 127.0.0.1:8001
```

This makes Gunicorn listen on the local loopback interface.

---

# 16. PROTECTING AGAINST DIRECTORY LISTING

Nginx can display a directory listing when autoindex is enabled.

Example:

```nginx
location /files/ {
    autoindex on;
}
```

This can expose filenames and directory structures to visitors.

For private files, do not enable directory listings.

Use:

```nginx
location /files/ {
    autoindex off;
}
```

`autoindex off` disables automatic directory listing.

Important: Disabling directory listing does not automatically make files private. You still need access controls.

---

# 17. PROTECTING AGAINST HOST HEADER ABUSE

The HTTP Host header identifies the requested hostname.

For example:

```text
Host: me.org
```

Applications sometimes use host information when generating absolute URLs, redirects and password-reset links.

If the application trusts arbitrary hostnames, attackers may exploit this behavior.

## A. Define valid hostnames

```nginx
server {
    listen 80;
    server_name me.org www.me.org;
}
```

## B. Configure a default server

Example:

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;

    server_name _;

    return 444;
}
```

`444` is a special Nginx response that closes the connection without sending a normal HTTP response.

This catches requests that do not match another server block on that listening address and port.

For HTTPS, also consider a default TLS server block because TLS negotiation happens before the HTTP Host header is processed.

Important: Nginx hostname matching and Django's `ALLOWED_HOSTS` serve different purposes. Configure both.

---

# 18. LOGGING AND MONITORING

Logs help you investigate suspicious requests and diagnose problems.

Nginx normally stores logs in:

```text
/var/log/nginx/
```

Important files:

```text
access.log
error.log
```

## A. Access log

Records requests received by Nginx.

View:

```bash
sudo tail -f /var/log/nginx/access.log
```

You may see:

```text
192.168.1.10 - - "GET /index.html HTTP/1.1" 200
```

This tells you:

- Client IP.
- Requested resource.
- HTTP method.
- Response status.

## B. Error log

Records errors and other diagnostic information.

View:

```bash
sudo tail -f /var/log/nginx/error.log
```

## C. Check failed requests

```bash
sudo grep ' 403 ' /var/log/nginx/access.log
```

Check 404 responses:

```bash
sudo grep ' 404 ' /var/log/nginx/access.log
```

Check repeated requests from an IP:

```bash
sudo grep '203.0.113.10' /var/log/nginx/access.log
```

These commands help with basic investigation, but a large production environment should use centralized logging and monitoring.

---

# 19. FAIL2BAN AND FIREWALL INTEGRATION

Nginx does not replace your operating-system firewall.

## A. UFW

Ubuntu commonly uses UFW as a firewall management tool.

Install:

```bash
sudo apt install ufw
```

Allow SSH before enabling the firewall, using the actual SSH port:

```bash
sudo ufw allow OpenSSH
```

Allow HTTP:

```bash
sudo ufw allow 80/tcp
```

Allow HTTPS:

```bash
sudo ufw allow 443/tcp
```

Enable:

```bash
sudo ufw enable
```

Check:

```bash
sudo ufw status verbose
```

The firewall controls network access to ports. Nginx controls HTTP/HTTPS request handling.

## B. Fail2ban

Fail2ban monitors logs and can temporarily ban IP addresses based on matching patterns.

Install:

```bash
sudo apt install fail2ban
```

Check:

```bash
sudo systemctl status fail2ban
```

Check jails:

```bash
sudo fail2ban-client status
```

Fail2ban is particularly useful for services such as SSH and can also be configured for suitable Nginx log patterns.

Do not assume that simply installing Fail2ban automatically protects every Nginx endpoint. You must configure the appropriate jail and filter.

Also, rate limiting and Fail2ban solve different problems:

- Nginx rate limiting controls request frequency.
- Fail2ban detects configured patterns and can block offending addresses at the firewall level.

---

# 20. SELINUX AND APPARMOR

Nginx can be restricted by mandatory access-control systems.

## A. SELinux

Commonly used on:

- RHEL
- Rocky Linux
- AlmaLinux
- Fedora

Check status:

```bash
getenforce
```

Possible results:

```text
Enforcing
Permissive
Disabled
```

Check file labels:

```bash
ls -Z /var/www/
```

For website content outside the normal location:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/me.org(/.*)?"
```

Apply:

```bash
sudo restorecon -Rv /srv/me.org
```

For web-server writable content, an appropriate label is:

```text
httpd_sys_rw_content_t
```

Investigate SELinux denials rather than disabling SELinux.

## B. AppArmor

Ubuntu commonly uses AppArmor.

Check:

```bash
sudo aa-status
```

AppArmor controls what applications can access through security profiles.

For Nginx, a profile may restrict:

- Files it can read.
- Directories it can access.
- Network operations.
- Files it can write.

Do not modify an AppArmor profile blindly. Inspect the active profile and its denial logs first.

---

# 21. COMPLETE NGINX SECURITY CONFIGURATION

The following example combines several security controls.

It assumes:

- Your domain is `me.org`.
- Your static website is in `/var/www/me.org`.
- Your Django application listens on `127.0.0.1:8001`.
- You already have valid TLS certificates.
- Your application has been tested with the proposed request limits.

## A. Global security settings

Create:

```bash
sudo nano /etc/nginx/conf.d/security.conf
```

Add:

```nginx
# Hide the Nginx version number
server_tokens off;


# Request rate limit
limit_req_zone $binary_remote_addr zone=api_limit:10m rate=5r/s;


# Connection limit
limit_conn_zone $binary_remote_addr zone=conn_limit:10m;


# Request size restriction
client_max_body_size 10M;


# Timeout restrictions
client_header_timeout 10s;
client_body_timeout 15s;
send_timeout 15s;
keepalive_timeout 30s;
```

## B. Website configuration

Create:

```bash
sudo nano /etc/nginx/sites-available/me.org
```

Add:

```nginx
# HTTP to HTTPS redirect
server {
    listen 80;
    listen [::]:80;

    server_name me.org www.me.org;

    return 301 https://$host$request_uri;
}


# HTTPS website
server {
    listen 443 ssl;
    listen [::]:443 ssl;

    server_name me.org www.me.org;


    # TLS certificates
    ssl_certificate /etc/letsencrypt/live/me.org/fullchain.pem;

    ssl_certificate_key /etc/letsencrypt/live/me.org/privkey.pem;

    ssl_protocols TLSv1.2 TLSv1.3;


    # Website files
    root /var/www/me.org;

    index index.html;


    # Connection restriction
    limit_conn conn_limit 10;


    # Security headers
    add_header X-Content-Type-Options "nosniff" always;

    add_header X-Frame-Options "SAMEORIGIN" always;

    add_header Referrer-Policy "strict-origin-when-cross-origin" always;

    add_header Strict-Transport-Security "max-age=31536000" always;


    # Custom error page
    error_page 404 /errors/404.html;


    # Main website
    location / {
        try_files $uri $uri/ =404;
    }


    # Django API
    location /api/ {

        limit_req zone=api_limit burst=10 nodelay;

        limit_req_status 429;

        client_max_body_size 10M;

        proxy_pass http://127.0.0.1:8001;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;
    }


    # Block hidden files
    location ~ /\.(?!well-known).* {
        deny all;
    }


    # Disable directory listings
    autoindex off;
}
```

Enable:

```bash
sudo ln -s /etc/nginx/sites-available/me.org /etc/nginx/sites-enabled/me.org
```

Test:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

**Important notes about this example:**

1. It is a learning baseline, not a complete production security policy.
2. The default server block should also be configured to handle unknown hostnames.
3. The rate limit must be adjusted to your application's real traffic.
4. The static website and API may need different upload limits.
5. Add a custom CSP only after understanding your application's resource requirements.
6. If Nginx is behind a load balancer or CDN, configure trusted real-IP handling correctly before relying on client-IP restrictions.
7. Make sure the error page exists and that the relevant files are readable.

---

# 22. TESTING YOUR SECURITY CONFIGURATION

After making changes, test them.

## A. Test Nginx syntax

```bash
sudo nginx -t
```

## B. Display loaded configuration

```bash
sudo nginx -T
```

## C. Check response headers

```bash
curl -I https://me.org
```

Look for:

```text
HTTP/2 200
server: nginx
x-content-type-options: nosniff
x-frame-options: SAMEORIGIN
strict-transport-security: max-age=31536000
```

The exact headers depend on your configuration.

## D. Test HTTP redirect

```bash
curl -I http://me.org
```

Look for:

```text
HTTP/1.1 301 Moved Permanently
Location: https://me.org/
```

## E. Test blocked files

```bash
curl -I https://me.org/.env
```

Expected result:

```text
403 Forbidden
```

## F. Test restricted methods

```bash
curl -i -X DELETE https://me.org/
```

If your configuration denies DELETE, expect an appropriate rejection.

## G. Test rate limiting

For example:

```bash
for i in {1..20}; do
    curl -s -o /dev/null -w "%{http_code}\n" https://me.org/api/
done
```

This sends repeated requests and lets you observe rate-limiting behavior.

Use this only against your own server.

---

# 23. IMPORTANT SECURITY COMMANDS

| Command | Purpose |
|---|---|
| `nginx -v` | Check Nginx version |
| `nginx -V` | Check build information |
| `sudo nginx -t` | Test configuration |
| `sudo nginx -T` | Display loaded configuration |
| `sudo systemctl reload nginx` | Reload Nginx |
| `sudo tail -f /var/log/nginx/access.log` | Monitor requests |
| `sudo tail -f /var/log/nginx/error.log` | Monitor errors |
| `sudo ufw status verbose` | Check firewall rules |
| `sudo fail2ban-client status` | Check Fail2ban |
| `sudo ss -lntp` | View listening TCP ports |
| `sudo aa-status` | Check AppArmor |
| `getenforce` | Check SELinux mode |
| `curl -I https://me.org` | Inspect response headers |
| `sudo certbot renew --dry-run` | Test certificate renewal |

---

# FINAL SECURITY CHECKLIST

Before putting your Nginx server on the internet, consider the following:

## Basic hardening

- [ ] Disable Nginx version disclosure.
- [ ] Keep Nginx and system packages updated.
- [ ] Remove unnecessary default websites.
- [ ] Use correct file permissions.
- [ ] Run application backends with restricted privileges.

## HTTPS

- [ ] Obtain a valid TLS certificate.
- [ ] Redirect HTTP to HTTPS.
- [ ] Permit only TLS 1.2 and TLS 1.3.
- [ ] Protect certificate private keys.
- [ ] Verify automatic certificate renewal.
- [ ] Configure HSTS after HTTPS is working.

## Access control

- [ ] Restrict administration endpoints.
- [ ] Configure authentication where required.
- [ ] Restrict unnecessary HTTP methods.
- [ ] Protect hidden files and sensitive directories.
- [ ] Disable unnecessary directory listings.

## Request protection

- [ ] Configure rate limiting.
- [ ] Configure connection limits where appropriate.
- [ ] Set request body size limits.
- [ ] Configure suitable timeouts.
- [ ] Test behavior with legitimate traffic.

## Monitoring

- [ ] Monitor access logs.
- [ ] Monitor error logs.
- [ ] Configure firewall rules.
- [ ] Consider Fail2ban.
- [ ] Monitor failed authentication attempts.
- [ ] Investigate unexpected traffic patterns.

## Application security

- [ ] Protect Django's secret key.
- [ ] Configure Django `ALLOWED_HOSTS`.
- [ ] Use appropriate CSRF protection.
- [ ] Keep Gunicorn inaccessible from the public internet.
- [ ] Protect database credentials.
- [ ] Validate uploaded files in the application.

---

# FINAL LESSON

Remember that Nginx security is not just about adding security directives.

It is about controlling:

1. WHO can access your server.
2. WHAT resources they can access.
3. HOW frequently they can make requests.
4. HOW MUCH data they can send.
5. HOW LONG they can hold server resources.
6. HOW communication is encrypted.
7. WHAT information your server reveals.
8. HOW suspicious activity is detected and investigated.

The objective is to reduce the attack surface while allowing legitimate users to access your application.

**Never copy a security configuration blindly. Understand the purpose of each directive, test it, and verify that it does not break legitimate application functionality.**
