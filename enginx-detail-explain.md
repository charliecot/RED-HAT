# NGINX WEB SERVER CONFIGURATION — COMPLETE REFERENCE GUIDE

**Operating System:** Ubuntu Server / Debian  
**Web Server:** Nginx  
**Example Domain:** `me.org`

---

# TABLE OF CONTENTS

1. Understanding Nginx
2. Important Nginx directories
3. Understanding `/var/www/`
4. Understanding Nginx configuration structure
5. `include` directive
6. `sites-available` and `sites-enabled`
7. `conf.d` configuration method
8. Creating custom configuration directories
9. Understanding symbolic links (`ln -s`)
10. Understanding `root`
11. Understanding `index`
12. Understanding `try_files`
13. Understanding Nginx variables (`$uri`)
14. Understanding `error_page`
15. Understanding `internal`
16. Understanding `return`
17. Understanding `location`
18. Complete static website configuration
19. Nginx reverse proxy configuration for Django
20. Nginx testing and reloading
21. Troubleshooting
22. Important commands summary

---

# 1. UNDERSTANDING NGINX

Nginx is a web server that can perform several functions:

- Serve static files such as HTML, CSS, JavaScript and images.
- Act as a reverse proxy.
- Distribute requests between multiple application servers (load balancing).
- Handle HTTPS connections.
- Cache responses.
- Serve multiple websites using virtual hosts.

Install Nginx:

```bash
sudo apt update
sudo apt install nginx
```

Check its status:

```bash
sudo systemctl status nginx
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Enable it to start automatically during boot:

```bash
sudo systemctl enable nginx
```

---

# 2. IMPORTANT NGINX DIRECTORIES

On Ubuntu, the main Nginx directory is:

```text
/etc/nginx/
```

Its structure commonly looks like this:

```text
/etc/nginx/
│
├── nginx.conf
│
├── mime.types
│
├── conf.d/
│
├── sites-available/
│
├── sites-enabled/
│
├── snippets/
│
├── modules-available/
│
└── modules-enabled/
```

### Explanation

| Directory/File | Purpose |
|---|---|
| `/etc/nginx/` | Main Nginx configuration directory |
| `nginx.conf` | Main configuration file |
| `mime.types` | Defines file extensions and their content types |
| `conf.d/` | Additional configuration files |
| `sites-available/` | Stores website configurations |
| `sites-enabled/` | Contains enabled website configurations |
| `snippets/` | Stores reusable configuration sections |
| `modules-available/` | Available module configurations |
| `modules-enabled/` | Enabled module configurations |

**Important:** This is a common Ubuntu/Debian layout. Other distributions may organize Nginx differently.

---

# 3. UNDERSTANDING /var/www/

Both Apache and Nginx commonly use:

```text
/var/www/
```

This directory stores website files.

For example:

```text
/var/www/
│
├── me.org/
│   ├── index.html
│   ├── about.html
│   ├── contact.html
│   │
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   └── app.js
│   │
│   └── images/
│       └── logo.png
│
└── example.com/
    ├── index.html
    └── assets/
```

Create your website directory:

```bash
sudo mkdir -p /var/www/me.org
```

Create an index page:

```bash
sudo nano /var/www/me.org/index.html
```

Example HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>
    <h1>Welcome to my website</h1>
</body>
</html>
```

## Important distinction

| Directory | Purpose |
|---|---|
| `/etc/nginx/` | Nginx configurations |
| `/var/www/` | Website files |
| `/var/log/nginx/` | Nginx logs |
| `/var/cache/nginx/` | Nginx cache files, when configured |
| `/run/nginx/` | Runtime files, depending on distribution configuration |

The location of your website files is determined by the `root` directive.

---

# 4. UNDERSTANDING NGINX CONFIGURATION STRUCTURE

Nginx configurations use different levels of blocks.

Example:

```nginx
http {

    server {

        location / {

            # Configuration directives

        }

    }

}
```

### A. Main context

The main context is outside all other blocks.

It contains global settings, such as the worker process configuration.

### B. HTTP context

```nginx
http {
    # HTTP-related settings
}
```

Contains configurations related to HTTP and HTTPS.

Examples:

- MIME types
- Compression
- Logging
- Virtual hosts
- HTTP security settings

### C. Server context

```nginx
server {
    listen 80;
    server_name me.org;
}
```

Defines a virtual host.

A server block represents a website or a particular HTTP endpoint.

### D. Location context

```nginx
location / {
    try_files $uri $uri/ =404;
}
```

Defines how Nginx handles requests matching a particular URL path.

For example:

```nginx
location /images/ {
    # Handle image requests
}
```

The request:

```text
https://me.org/images/logo.png
```

matches this location.

---

# 5. UNDERSTANDING THE INCLUDE DIRECTIVE

The `include` directive tells Nginx to load configuration files from another file or directory.

Syntax:

```nginx
include PATH;
```

Example:

```nginx
include /etc/nginx/mime.types;
```

This loads the MIME type configuration.

## A. Including all .conf files

```nginx
include /etc/nginx/conf.d/*.conf;
```

The wildcard `*.conf` means all matching files ending in `.conf`.

For example:

```text
/etc/nginx/conf.d/
│
├── security.conf
├── gzip.conf
└── custom.conf
```

Nginx loads these files through the include directive.

## B. Including one specific file

```nginx
include /etc/nginx/custom/security.conf;
```

This includes only that particular file.

## C. Creating your own directory

Create:

```bash
sudo mkdir -p /etc/nginx/custom.d
```

Open the main configuration:

```bash
sudo nano /etc/nginx/nginx.conf
```

Inside the `http {}` block, add:

```nginx
include /etc/nginx/custom.d/*.conf;
```

Now create your configuration:

```bash
sudo nano /etc/nginx/custom.d/security.conf
```

Example:

```nginx
server_tokens off;
```

This disables displaying the Nginx version in certain generated error and response information.

**Important:** The included file must contain directives valid in the context where you include it.

For example, a `server {}` block belongs inside `http {}`, not inside another `server {}` block.

---

# 6. SITES-AVAILABLE AND SITES-ENABLED

These directories are commonly used on Ubuntu and Debian.

## A. sites-available

Stores your website configurations.

Example:

```text
/etc/nginx/sites-available/
│
├── default
├── me.org
└── api.me.org
```

A configuration stored here is not automatically enabled merely because it exists.

## B. sites-enabled

Contains symbolic links to the website configurations you want Nginx to load.

Example:

```text
/etc/nginx/sites-enabled/
│
├── me.org -> ../sites-available/me.org
└── api.me.org -> ../sites-available/api.me.org
```

Nginx loads these through:

```nginx
include /etc/nginx/sites-enabled/*;
```

You can find this directive inside the `http {}` block in `/etc/nginx/nginx.conf`.

## C. Creating a website configuration

```bash
sudo nano /etc/nginx/sites-available/me.org
```

Add:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name me.org www.me.org;

    root /var/www/me.org;

    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

## D. Enable the website

```bash
sudo ln -s /etc/nginx/sites-available/me.org \
/etc/nginx/sites-enabled/me.org
```

## E. Disable the website

```bash
sudo unlink /etc/nginx/sites-enabled/me.org
```

This removes the symbolic link but leaves the original configuration untouched.

Then test and reload:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

---

# 7. USING conf.d

`conf.d` is another way to organize Nginx configurations.

Example:

```text
/etc/nginx/conf.d/
│
├── me.org.conf
├── api.conf
├── security.conf
└── gzip.conf
```

Nginx normally includes this directory through:

```nginx
include /etc/nginx/conf.d/*.conf;
```

Create a configuration:

```bash
sudo nano /etc/nginx/conf.d/me.org.conf
```

Example:

```nginx
server {
    listen 80;
    server_name me.org;

    root /var/www/me.org;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

Unlike `sites-available`, files placed in an included `conf.d` directory are normally loaded directly.

To disable a configuration, you can remove or rename the file so it no longer matches the include pattern. Be careful not to leave backup files ending in `.conf` if they contain duplicate server blocks.

## Comparison

| Feature | sites-available/enabled | conf.d |
|---|---|---|
| Stores configurations | Yes | Yes |
| Loads enabled configurations | Through symbolic links | Directly through include |
| Enable/disable | Add/remove links | Move/rename files |
| Common on Ubuntu | Yes | Yes |
| Can contain server blocks | Yes | Yes |
| Can contain shared settings | Yes | Yes |

**Recommendation:** Learn both approaches. You can use `sites-available` for website management and `conf.d` for shared configuration, but this is an organizational choice, not a strict Nginx requirement.

Avoid defining the same virtual host twice.

---

# 8. UNDERSTANDING SYMBOLIC LINKS (ln -s)

A symbolic link is a reference to another file or directory.

It is similar to a Windows shortcut, although the underlying implementation is different.

## Syntax

```bash
ln -s SOURCE LINK_NAME
```

- `SOURCE`: Original file or directory.
- `LINK_NAME`: Where you want to create the symbolic link.

## Example

Suppose you have:

```text
/home/charles/documents/report.txt
```

You want to access it from your Desktop.

```bash
ln -s /home/charles/documents/report.txt \
/home/charles/Desktop/report.txt
```

Now:

```text
Desktop/
└── report.txt -> /home/charles/documents/report.txt
```

When you open the link, you access the original file.

## Creating a directory link

```bash
ln -s /var/www/me.org ~/mywebsite
```

Now:

```bash
cd ~/mywebsite
```

takes you to the original directory.

## Important commands

| Command | Purpose |
|---|---|
| `ln -s SOURCE LINK` | Create symbolic link |
| `ls -l` | View links |
| `readlink LINK` | Display link target |
| `readlink -f LINK` | Resolve the target path |
| `unlink LINK` | Remove one link |
| `rm LINK` | Also removes a symbolic link |

### Difference between ln and ln -s

```bash
ln original.txt hardlink.txt
```

Creates a hard link.

```bash
ln -s original.txt symlink.txt
```

Creates a symbolic link.

A hard link shares the same inode as the original file. A symbolic link stores a path pointing to its target.

For Nginx website management, `ln -s` is the usual method.

---

# 9. UNDERSTANDING ROOT

The `root` directive tells Nginx which directory contains the website files.

Example:

```nginx
server {
    root /var/www/me.org;
}
```

Suppose the browser requests:

```text
https://me.org/about.html
```

Nginx maps the URI to the filesystem path:

```text
/var/www/me.org/about.html
```

The mapping is:

```text
root + URI = filesystem path
```

Another example:

```nginx
root /var/www/me.org;
```

Request:

```text
/images/logo.png
```

Filesystem path:

```text
/var/www/me.org/images/logo.png
```

## root inside location

You can also define `root` inside a location.

Example:

```nginx
location /downloads/ {
    root /var/www;
}
```

Request:

```text
/downloads/file.pdf
```

Filesystem path:

```text
/var/www/downloads/file.pdf
```

Notice that Nginx appends the complete URI to the root path.

Do not confuse `root` with `alias`. They have different path-mapping behavior.

---

# 10. UNDERSTANDING INDEX

The `index` directive specifies which files Nginx should look for when a directory is requested.

Syntax:

```nginx
index FILE1 FILE2 FILE3;
```

Example:

```nginx
index index.html index.htm index.php;
```

Nginx checks the filenames in the order specified.

Suppose your directory contains:

```text
/var/www/me.org/
│
├── index.php
├── index.html
└── index.htm
```

With:

```nginx
index index.html index.htm index.php;
```

Nginx selects `index.html` first if it exists.

If it does not exist, it checks `index.htm`, followed by `index.php`.

**Important:** Nginx does not execute PHP by itself. You need PHP-FPM and the appropriate FastCGI configuration.

## Can you have only one index?

Yes.

```nginx
index index.html;
```

You can also have multiple filenames:

```nginx
index index.html index.htm;
```

## Different index directives

```nginx
http {
    index index.html;

    server {
        server_name me.org;

        index index.html index.htm;

        location /admin/ {
            index index.php index.html;
        }
    }
}
```

This allows different index configurations at different levels.

---

# 11. UNDERSTANDING try_files

This is one of the most important Nginx directives for serving static websites.

`try_files` checks whether specified files or directories exist.

It checks from left to right.

## Basic syntax

```nginx
try_files FILE1 FILE2 FILE3 LAST_PARAMETER;
```

The last parameter is the fallback action.

For example:

```nginx
try_files $uri $uri/ $uri.html =404;
```

Nginx checks the paths in this order:

1. `$uri`
2. `$uri/`
3. `$uri.html`
4. If nothing matches, return 404.

## A. Understanding $uri

`$uri` is an Nginx variable representing the current normalized URI path.

It does not contain the domain name or query string.

Suppose someone visits:

```text
https://me.org/about.html
```

Then:

```nginx
$uri
```

has the value:

```text
/about.html
```

If your root is:

```nginx
root /var/www/me.org;
```

Nginx checks:

```text
/var/www/me.org/about.html
```

If the file exists, it is served.

## B. Understanding $uri/

The trailing slash tells Nginx to check whether the requested path is a directory.

Suppose someone visits:

```text
https://me.org/blog
```

Nginx checks:

```text
/var/www/me.org/blog/
```

If the directory exists, the index module can look for an index file inside it.

For example:

```text
/var/www/me.org/blog/index.html
```

If the index file exists, Nginx can serve it.

Important: `$uri/` checks for a directory. It does not itself append `index.html`.

## C. Understanding $uri.html

This expression appends `.html` to the requested URI.

Suppose:

```text
$uri = /about
```

Then:

```nginx
$uri.html
```

becomes:

```text
/about.html
```

If your root is:

```text
/var/www/me.org
```

Nginx checks:

```text
/var/www/me.org/about.html
```

This allows visitors to access:

```text
https://me.org/about
```

without typing:

```text
https://me.org/about.html
```

## D. Understanding the complete try_files directive

```nginx
location / {
    try_files $uri $uri/ $uri.html =404;
}
```

Suppose your website looks like this:

```text
/var/www/me.org/
│
├── index.html
├── about.html
├── contact.html
│
├── blog/
│   └── index.html
│
└── images/
    └── logo.png
```

A visitor requests:

```text
https://me.org/about
```

Nginx checks:

| Order | Expression | Filesystem path | Result |
|---|---|---|---|
| 1 | `$uri` | `/var/www/me.org/about` | Not found |
| 2 | `$uri/` | `/var/www/me.org/about/` | Not found |
| 3 | `$uri.html` | `/var/www/me.org/about.html` | Found |

Nginx serves `about.html`.

Another example:

Visitor requests:

```text
https://me.org/blog
```

Checks:

```text
1. /var/www/me.org/blog
2. /var/www/me.org/blog/
```

If the directory exists, Nginx can process its index file.

## E. Why does the order matter?

Consider:

```nginx
try_files $uri $uri/ $uri.html =404;
```

Nginx checks the requested file first.

If you change the order:

```nginx
try_files $uri.html $uri $uri/ =404;
```

Nginx checks the `.html` file first.

Therefore, the first matching candidate determines what is served.

## F. Understanding =404

```nginx
try_files $uri $uri/ $uri.html =404;
```

`=404` is the final action.

It tells Nginx:

If none of the specified paths exists, return HTTP 404.

HTTP 404 means:

```text
Not Found
```

## G. Other try_files examples

For a basic static website:

```nginx
try_files $uri $uri/ =404;
```

For a website using extensionless HTML URLs:

```nginx
try_files $uri $uri/ $uri.html =404;
```

For a React single-page application:

```nginx
try_files $uri $uri/ /index.html;
```

Here, if the requested file or directory does not exist, Nginx internally falls back to `/index.html`.

React's frontend router can then handle the requested route.

For a Django application, you normally use a reverse proxy for application routes instead of treating Django URLs as static files.

---

# 12. UNDERSTANDING NGINX VARIABLES

Nginx provides variables that contain information about the request.

Some important variables:

| Variable | Meaning |
|---|---|
| `$uri` | Current normalized URI path |
| `$request_uri` | Original request URI, including query arguments |
| `$host` | Request host name |
| `$remote_addr` | Client IP address |
| `$scheme` | HTTP or HTTPS |
| `$request_method` | GET, POST, PUT, DELETE, etc. |
| `$server_name` | Name of the matching server |
| `$args` | Query string arguments |
| `$document_root` | Current root or alias-related document root value |
| `$request_filename` | Filesystem path corresponding to the current request |

Example:

A visitor requests:

```text
https://me.org/products?id=20
```

Possible values:

```text
$scheme       = https
$host         = me.org
$uri          = /products
$args         = id=20
$request_uri  = /products?id=20
```

The important difference:

- `$uri` contains the path.
- `$request_uri` contains the original request URI, including query arguments.

---

# 13. UNDERSTANDING error_page

The `error_page` directive allows you to display custom pages when HTTP errors occur.

Instead of showing a generic error page, you can create your own.

## Syntax

```nginx
error_page ERROR_CODE URI;
```

Example:

```nginx
error_page 404 /errors/404.html;
```

This means:

When a 404 error occurs, internally handle it using:

```text
/errors/404.html
```

## A. Create an error directory

```bash
sudo mkdir -p /var/www/me.org/errors
```

Create a 404 page:

```bash
sudo nano /var/www/me.org/errors/404.html
```

Example:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Page Not Found</title>
</head>
<body>
    <h1>404 - Page Not Found</h1>
    <p>The page you requested does not exist.</p>
    <a href="/">Return Home</a>
</body>
</html>
```

## B. Configure error_page

```nginx
server {
    listen 80;
    server_name me.org;

    root /var/www/me.org;

    index index.html;

    error_page 404 /errors/404.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

What happens?

A visitor requests:

```text
https://me.org/unknown-page
```

Nginx checks whether the requested resource exists.

If it does not, Nginx returns a 404 internally and uses:

```text
/var/www/me.org/errors/404.html
```

The browser normally retains the original URL.

This is an internal error-page handling operation, not a browser redirect.

## C. Handling multiple errors

```nginx
error_page 403 /errors/403.html;

error_page 404 /errors/404.html;

error_page 500 502 503 504 /errors/50x.html;
```

HTTP status codes:

| Code | Meaning |
|---|---|
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 405 | Method Not Allowed |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |
| 504 | Gateway Timeout |

You can group multiple status codes to use the same error page.

## D. Understanding error_page with =

Example:

```nginx
error_page 404 =200 /errors/not-found.html;
```

This tells Nginx to use the specified error-page handling but return HTTP 200.

HTTP 200 means OK.

This is generally not recommended for genuine missing pages because it makes a missing resource appear successful to clients and search engines.

Normally, preserve the original error status.

---

# 14. UNDERSTANDING internal

The `internal` directive restricts direct external access to a location.

Example:

```nginx
location = /errors/404.html {
    internal;
}
```

What does this mean?

A visitor cannot directly request:

```text
https://me.org/errors/404.html
```

However, Nginx can internally access that location when handling an error.

## Complete example

```nginx
server {
    listen 80;
    server_name me.org;

    root /var/www/me.org;

    error_page 404 /errors/404.html;

    location / {
        try_files $uri $uri/ =404;
    }

    location = /errors/404.html {
        internal;
    }
}
```

This gives you:

- Custom 404 error handling.
- Protection against direct external requests to the internal error-page location.

Important: `internal` is not a replacement for file permissions or authentication. It restricts direct external requests to that Nginx location.

---

# 15. UNDERSTANDING return

The `return` directive immediately sends a response to the client.

It can return an HTTP status code, text, or redirect.

## A. Return 404

```nginx
location /private {
    return 404;
}
```

Requests matching this location receive a 404 response.

## B. Redirect HTTP to HTTPS

```nginx
server {
    listen 80;
    server_name me.org www.me.org;

    return 301 https://$host$request_uri;
}
```

This permanently redirects HTTP requests to HTTPS.

## C. Return 403

```nginx
location /restricted/ {
    return 403;
}
```

The client receives:

```text
403 Forbidden
```

## D. Return a simple message

```nginx
location = /health {
    default_type text/plain;
    return 200 "Nginx is working";
}
```

This can be used for a simple health-check endpoint.

---

# 16. UNDERSTANDING location

The `location` directive tells Nginx how to handle different URL paths.

Syntax:

```nginx
location MATCHING_TYPE PATH {
    # Configuration
}
```

Common location types:

## A. Prefix matching

```nginx
location /images/ {
    # Handle image requests
}
```

Matches requests beginning with:

```text
/images/
```

Examples:

```text
/images/logo.png
/images/banner.jpg
/images/icons/home.svg
```

## B. Exact matching

```nginx
location = /about {
    # Handle exactly /about
}
```

Matches:

```text
/about
```

It does not match:

```text
/about/team
```

## C. Regular expression matching

```nginx
location ~* \.(jpg|jpeg|png|gif)$ {
    # Handle image extensions
}
```

The `~*` means case-insensitive regular expression matching.

## D. Priority

Nginx location matching has a defined selection order.

Important rules include:

1. Exact matches (`=`) take priority.
2. The longest matching prefix is selected.
3. `^~` prevents regular-expression locations from overriding the selected prefix.
4. Regular-expression locations are evaluated in configuration order.
5. If no regular expression wins, the longest prefix is used.

Example:

```nginx
location = /about {
    return 200 "Exact match";
}

location /images/ {
    # Images
}

location ~* \.css$ {
    # CSS files
}
```

---

# 17. COMPLETE STATIC WEBSITE CONFIGURATION

Now combine the concepts.

Website structure:

```text
/var/www/me.org/
│
├── index.html
├── about.html
├── contact.html
│
├── blog/
│   └── index.html
│
├── images/
│   └── logo.png
│
└── errors/
    ├── 403.html
    └── 404.html
```

Create the website directory:

```bash
sudo mkdir -p /var/www/me.org/errors
```

Create the website configuration:

```bash
sudo nano /etc/nginx/sites-available/me.org
```

Configuration:

```nginx
server {
    listen 80;
    listen [::]:80;

    server_name me.org www.me.org;

    root /var/www/me.org;

    index index.html index.htm;

    # Custom error pages
    error_page 403 /errors/403.html;
    error_page 404 /errors/404.html;

    # Main website
    location / {
        try_files $uri $uri/ $uri.html =404;
    }

    # Prevent direct access to error pages
    location ^~ /errors/ {
        internal;
    }
}
```

Enable the website:

```bash
sudo ln -s /etc/nginx/sites-available/me.org \
/etc/nginx/sites-enabled/me.org
```

Test:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

---

# 18. NGINX REVERSE PROXY FOR DJANGO

Nginx can serve your React frontend and forward API requests to Django.

Example architecture:

```text
                    INTERNET
                        |
                        |
                     NGINX
                        |
              -------------------
              |                 |
              |                 |
          React Frontend     Django API
          Static Files       Gunicorn
          /var/www/me.org    127.0.0.1:8001
```

Example configuration:

```nginx
server {
    listen 80;
    server_name me.org www.me.org;

    root /var/www/me.org/dist;

    index index.html;

    # React frontend
    location / {
        try_files $uri $uri/ /index.html;
    }

    # Django API
    location /api/ {
        proxy_pass http://127.0.0.1:8001;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Django static files
    location /static/ {
        alias /var/www/django-static/;
    }

    # Django media files
    location /media/ {
        alias /var/www/django-media/;
    }
}
```

Important:

- React's `dist/` directory contains its built frontend files.
- Gunicorn runs your Django application.
- Nginx forwards `/api/` requests to Gunicorn.
- Django static files should be collected using `collectstatic`.
- Uploaded media files should be stored separately and protected appropriately.

The `proxy_pass` example above does not include a trailing URI, so the original request URI is passed to Django.

---

# 19. NGINX TESTING AND RELOADING

Whenever you modify an Nginx configuration, test it before applying the changes.

## A. Test configuration

```bash
sudo nginx -t
```

If successful, you should see a message indicating that the syntax is OK and the test is successful.

## B. Reload Nginx

```bash
sudo systemctl reload nginx
```

Reloading applies configuration changes without a full service restart.

## C. Restart Nginx

```bash
sudo systemctl restart nginx
```

A restart stops and starts the service.

Prefer reload for ordinary configuration changes.

## D. Check status

```bash
sudo systemctl status nginx
```

## E. Check configuration

```bash
sudo nginx -T
```

This displays the complete loaded configuration, including included files.

## F. Check logs

Error log:

```bash
sudo tail -f /var/log/nginx/error.log
```

Access log:

```bash
sudo tail -f /var/log/nginx/access.log
```

---

# 20. TROUBLESHOOTING

## Problem 1: 403 Forbidden

Possible causes:

- Incorrect file permissions.
- Nginx cannot traverse a parent directory.
- SELinux or AppArmor denies access.
- Directory listing is disabled and no index file exists.

Check:

```bash
ls -ld /var/www/me.org
ls -l /var/www/me.org
```

## Problem 2: 404 Not Found

Possible causes:

- The requested file does not exist.
- Incorrect `root` path.
- Incorrect `try_files` configuration.
- Incorrect URL.

Check:

```bash
sudo nginx -t
```

And inspect:

```bash
sudo tail -f /var/log/nginx/error.log
```

## Problem 3: 502 Bad Gateway

Common causes:

- Gunicorn is not running.
- Incorrect upstream address.
- Nginx cannot connect to the application server.
- Application server is listening on another port.

Check:

```bash
sudo systemctl status gunicorn
```

Check listening ports:

```bash
sudo ss -lntp
```

## Problem 4: Nginx configuration test fails

Run:

```bash
sudo nginx -t
```

Look for:

- Missing semicolons.
- Incorrect braces.
- Invalid directives.
- Duplicate conflicting server configurations.
- Incorrect include paths.

---

# 21. IMPORTANT SECURITY NOTE: SELINUX AND APPARMOR

Traditional Linux permissions are not the only access-control mechanism.

Linux also supports Mandatory Access Control (MAC).

## SELinux

Commonly used on:

- RHEL
- Rocky Linux
- AlmaLinux
- Fedora

SELinux uses security labels and policies.

For web content outside the normal directory, you may need to assign an appropriate file context.

Example:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t "/srv/me.org(/.*)?"
```

Apply the label:

```bash
sudo restorecon -Rv /srv/me.org
```

For web-server writable content, an appropriate type is:

```text
httpd_sys_rw_content_t
```

Only grant write access to directories that genuinely need it.

## AppArmor

Ubuntu commonly uses AppArmor instead of SELinux by default.

Check:

```bash
sudo aa-status
```

AppArmor controls application access through security profiles.

Remember:

- DAC: Traditional Linux file permissions.
- SELinux: Label-based mandatory access control.
- AppArmor: Profile-based mandatory access control.

A service must be allowed by all applicable security mechanisms.

---

# 22. IMPORTANT COMMANDS SUMMARY

| Command | Purpose |
|---|---|
| `sudo apt install nginx` | Install Nginx |
| `sudo systemctl start nginx` | Start Nginx |
| `sudo systemctl stop nginx` | Stop Nginx |
| `sudo systemctl restart nginx` | Restart Nginx |
| `sudo systemctl reload nginx` | Reload configuration |
| `sudo systemctl enable nginx` | Enable automatic startup |
| `sudo nginx -t` | Test configuration |
| `sudo nginx -T` | Display loaded configuration |
| `sudo ln -s SOURCE LINK` | Create symbolic link |
| `sudo unlink LINK` | Remove symbolic link |
| `ls -l` | List files and links |
| `readlink LINK` | Display link target |
| `sudo tail -f /var/log/nginx/error.log` | Watch error log |
| `sudo tail -f /var/log/nginx/access.log` | Watch access log |
| `sudo ss -lntp` | Display listening TCP ports |

---

# FINAL THINGS TO REMEMBER

1. `/etc/nginx/` stores Nginx configuration files.
2. `/var/www/` commonly stores website files.
3. `include` loads other configuration files.
4. `sites-available` stores website configurations.
5. `sites-enabled` contains links to configurations Nginx should load.
6. `conf.d` loads additional configuration files.
7. `ln -s` creates a symbolic link.
8. `unlink` removes a symbolic link.
9. `root` determines the filesystem directory used to map request paths.
10. `index` specifies default files for directory requests.
11. `try_files` checks files and directories in the order specified.
12. `$uri` represents the current normalized request path.
13. `$uri/` checks for a directory.
14. `$uri.html` appends `.html` to the URI.
15. `=404` returns a Not Found response when no candidate matches.
16. `error_page` defines custom error handling.
17. `internal` restricts direct external access to a location.
18. `return` sends an immediate response or redirect.
19. `location` determines how requests are handled.
20. `nginx -t` tests configuration before reloading.

**Best practice:** Understand the purpose of each directive rather than memorizing configurations. Once you understand how Nginx maps URLs to filesystem paths, loads configurations, selects locations and handles errors, you can build configurations for different websites and applications confidently.
