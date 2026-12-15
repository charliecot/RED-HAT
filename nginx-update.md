# NGINX LOAD BALANCING – COMPLETE REFERENCE GUIDE

## 1. What Is Load Balancing?

Load balancing is the process of distributing incoming network traffic across multiple backend servers.

Instead of allowing one application server to handle all incoming requests, a load balancer distributes those requests across several servers.

### Example

Imagine you have three Django application servers:

- Server 1: `192.168.1.10:8000`
- Server 2: `192.168.1.11:8000`
- Server 3: `192.168.1.12:8000`

Nginx receives requests from clients and distributes them among these servers.

```text
                 CLIENTS
                    |
                 INTERNET
                    |
             NGINX LOAD BALANCER
                    |
          -------------------------
          |           |           |
       SERVER 1    SERVER 2    SERVER 3
       Django      Django      Django
       Port 8000   Port 8000   Port 8000
```

## 2. Why Do We Need Load Balancing?

### A. Traffic Distribution

Distributes requests across multiple servers instead of overloading one server.

### B. High Availability

If one backend server becomes unavailable, Nginx can avoid sending traffic to it when using appropriate failure detection.

### C. Scalability

You can add more backend servers as your application grows.

### D. Better Resource Utilization

Multiple servers share the processing workload.

### E. Fault Tolerance

Your application can continue serving requests when one backend server fails, provided healthy servers remain available.

---

## 3. Understanding Nginx Configuration Structure

Before configuring load balancing, understand where Nginx stores its configuration files.

On Ubuntu/Debian, the main configuration directory is:

```text
/etc/nginx/
│
├── nginx.conf
│
├── conf.d/
│   └── django-upstream.conf
│
├── sites-available/
│   └── example.com
│
└── sites-enabled/
    └── example.com
```

### Understanding the directories

**A. nginx.conf**

This is the main Nginx configuration file.

It contains global settings and includes other configuration files.

Location:

```bash
/etc/nginx/nginx.conf
```

**B. conf.d/**

This directory is commonly used to store additional Nginx configuration files.

For example:

```bash
/etc/nginx/conf.d/django-upstream.conf
```

You can define your upstream server groups here.

**C. sites-available/**

This directory stores website configurations.

For example:

```bash
/etc/nginx/sites-available/example.com
```

**D. sites-enabled/**

This directory contains symbolic links to website configurations that should be enabled.

Example:

```bash
sudo ln -s /etc/nginx/sites-available/example.com \
/etc/nginx/sites-enabled/example.com
```

Important: These directories are not automatically loaded just because they exist. Nginx must have the appropriate `include` directives.

---

## 4. Understanding the Include Directive

The `include` directive tells Nginx to load configuration files from another location.

Open the main configuration:

```bash
sudo nano /etc/nginx/nginx.conf
```

Look for the `http` block:

```nginx
http {

    include /etc/nginx/conf.d/*.conf;

    include /etc/nginx/sites-enabled/*;

}
```

Explanation:

```nginx
include /etc/nginx/conf.d/*.conf;
```

Loads files ending in `.conf` from the `conf.d` directory.

```nginx
include /etc/nginx/sites-enabled/*;
```

Loads enabled website configurations.

The `*` is a wildcard that matches files or links in the specified directory.

### Important Context Rule

The `upstream` directive must be declared inside the `http` context.

It cannot be declared inside a `server` or `location` block.

Correct:

```nginx
http {

    upstream backend {
        server 192.168.1.10:8000;
        server 192.168.1.11:8000;
    }

}
```

Incorrect:

```nginx
server {

    upstream backend {
        server 192.168.1.10:8000;
    }

}
```

---

## 5. Understanding the Upstream Directive

The `upstream` directive defines a group of backend servers.

These are the application servers that Nginx will distribute requests to.

### Basic syntax

```nginx
upstream backend_servers {

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000;

}
```

Explanation:

- `upstream`: Defines a backend server group.
- `backend_servers`: The name you give the group.
- `server`: Defines an individual backend server.
- `192.168.1.10`: Backend server IP address.
- `8000`: Port on which the application listens.

You can use domain names instead of IP addresses when appropriate.

### Where should you write upstream?

You have three common options:

1. Inside the `http` block of `nginx.conf`.
2. In a separate `.conf` file inside `/etc/nginx/conf.d/`.
3. In a website configuration file loaded inside the `http` context.

**Recommended approach: Use a separate file in `conf.d/`.**

Create the file:

```bash
sudo nano /etc/nginx/conf.d/django-upstream.conf
```

Add:

```nginx
upstream django_backend {

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000;

}
```

Save the file.

Because `nginx.conf` includes `/etc/nginx/conf.d/*.conf`, Nginx will load this configuration automatically.

You do not need to include this file again inside your website configuration.

---

## 6. Understanding Load Balancing Algorithms

An algorithm determines how Nginx selects a backend server.

### A. Round Robin (Default)

Round Robin distributes requests among backend servers in sequence.

```nginx
upstream backend {

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000;

}
```

Distribution:

| Request | Selected Server |
|---|---|
| Request 1 | Server 1 |
| Request 2 | Server 2 |
| Request 3 | Server 3 |
| Request 4 | Server 1 |
| Request 5 | Server 2 |
| Request 6 | Server 3 |

Round Robin is the default method.

**Use case:** When backend servers have approximately equal processing capacity.

### B. Weighted Round Robin

Allows you to assign different weights to backend servers.

```nginx
upstream backend {

    server 192.168.1.10:8000 weight=5;

    server 192.168.1.11:8000 weight=3;

    server 192.168.1.12:8000 weight=1;

}
```

Explanation:

| Server | Weight | Approximate Share |
|---|---:|---:|
| Server 1 | 5 | 55.6% |
| Server 2 | 3 | 33.3% |
| Server 3 | 1 | 11.1% |

A higher weight means the server receives a larger share of requests.

**Use case:** When servers have different processing capacities.

### C. Least Connections

Sends a new request to the backend server with the fewest active connections.

```nginx
upstream backend {

    least_conn;

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000;

}
```

Example:

| Server | Active Connections |
|---|---:|
| Server 1 | 20 |
| Server 2 | 5 |
| Server 3 | 12 |

Server 2 is generally selected because it has fewer active connections.

**Use case:** Applications where requests take different amounts of time to complete.

### D. IP Hash

Uses the client's IP address to determine which backend server receives the request.

```nginx
upstream backend {

    ip_hash;

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000;

}
```

Requests from the same client IP are generally directed to the same backend while the backend group remains stable.

**Use case:** When you need some degree of client-to-server consistency.

### E. Generic Hash

Allows you to select a backend using a specified key.

```nginx
upstream backend {

    hash $request_uri consistent;

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000;

}
```

Explanation:

- `hash`: Activates hash-based selection.
- `$request_uri`: Uses the request URI as the hash key.
- `consistent`: Enables consistent hashing to reduce remapping when the backend group changes.

---

## 7. Important Upstream Server Parameters

### A. Weight

Controls the relative share of requests.

```nginx
server 192.168.1.10:8000 weight=5;
```

### B. Backup

Marks a server as a backup server.

```nginx
upstream backend {

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000 backup;

}
```

The backup server receives requests when the primary servers are unavailable.

### C. Down

Temporarily marks a server as unavailable for normal traffic.

```nginx
server 192.168.1.10:8000 down;
```

Useful during maintenance.

### D. Max Fails

Defines how many unsuccessful attempts should occur within the `fail_timeout` period before Nginx temporarily considers the server unavailable.

```nginx
server 192.168.1.10:8000 max_fails=3 fail_timeout=30s;
```

### E. Fail Timeout

Defines the period used for failure counting and temporary unavailability.

```nginx
server 192.168.1.10:8000 max_fails=3 fail_timeout=30s;
```

In this example:

- `max_fails=3`: Failure threshold.
- `fail_timeout=30s`: Failure counting window and temporary unavailable period.

These parameters provide passive failure detection, not independent active health checks.

---

## 8. Health Checks

Health checks determine whether a backend server is available to receive requests.

### A. Passive Health Checks

Open-source Nginx supports passive failure detection.

Nginx observes failures during actual requests.

```nginx
upstream backend {

    server 192.168.1.10:8000 max_fails=3 fail_timeout=30s;

    server 192.168.1.11:8000 max_fails=3 fail_timeout=30s;

}
```

When the failure threshold is reached, Nginx temporarily avoids the affected server.

### B. Active Health Checks

Active health checks send separate requests to backend servers to test their availability.

```text
Nginx
  |
  |---- Health check ----> Server 1
  |
  |---- Health check ----> Server 2
  |
  |---- Health check ----> Server 3
```

Active health checks are available in Nginx Plus. They are not a standard built-in feature of Nginx Open Source.

External monitoring tools can also monitor backend availability.

---

## 9. Configuring the Website to Use Upstream

Defining an upstream group does not automatically send traffic to those servers.

You must use `proxy_pass` inside a `location` block.

Create a website configuration:

```bash
sudo nano /etc/nginx/sites-available/example.com
```

Add:

```nginx
server {

    listen 80;

    server_name example.com;

    location / {

        proxy_pass http://django_backend;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

    }

}
```

Enable the website:

```bash
sudo ln -s /etc/nginx/sites-available/example.com \
/etc/nginx/sites-enabled/example.com
```

### Understanding proxy_pass

```nginx
proxy_pass http://django_backend;
```

Here, `django_backend` is the name of the upstream group defined in:

```text
/etc/nginx/conf.d/django-upstream.conf
```

Nginx uses that group to select the backend server.

### Understanding proxy_set_header

**Host**

```nginx
proxy_set_header Host $host;
```

Preserves the original hostname.

**X-Real-IP**

```nginx
proxy_set_header X-Real-IP $remote_addr;
```

Passes the client IP as seen by Nginx.

**X-Forwarded-For**

```nginx
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

Maintains the client and proxy forwarding chain.

**X-Forwarded-Proto**

```nginx
proxy_set_header X-Forwarded-Proto $scheme;
```

Indicates whether the original connection used HTTP or HTTPS.

Only trust forwarding headers from known and trusted proxies.

---

## 10. Complete Example: HTTPS Load Balancing

```nginx
upstream django_backend {

    least_conn;

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000;

}

server {

    listen 80;

    server_name example.com www.example.com;

    return 301 https://$host$request_uri;

}

server {

    listen 443 ssl;

    server_name example.com www.example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;

    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    location / {

        proxy_pass http://django_backend;

        proxy_set_header Host $host;

        proxy_set_header X-Real-IP $remote_addr;

        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_set_header X-Forwarded-Proto $scheme;

    }

}
```

This configuration:

1. Redirects HTTP traffic to HTTPS.
2. Receives HTTPS requests.
3. Terminates the client's TLS connection.
4. Distributes requests to Django backend servers.
5. Returns the backend response to the client.

The example uses HTTP between Nginx and the backend servers. Protect this internal communication appropriately in production.

---

## 11. Sticky Sessions

A sticky session means that a client is repeatedly directed to the same backend server.

Example:

```text
Client A ---> Server 1

Client B ---> Server 2

Client C ---> Server 3
```

IP Hash provides basic session persistence.

However, it is often better to store sessions centrally using Redis or a database so that users can move between application servers without losing their sessions.

---

## 12. Load Balancing with Docker

Nginx can distribute traffic among application containers.

Example:

```text
                INTERNET
                    |
                  NGINX
                    |
          ---------------------
          |         |         |
       Django 1  Django 2  Django 3
       Container Container Container
          |         |         |
          ---------------------
                    |
                 DATABASE
```

Example upstream:

```nginx
upstream django_backend {

    server django1:8000;

    server django2:8000;

    server django3:8000;

}
```

Here, `django1`, `django2`, and `django3` are Docker network DNS names.

The Nginx container must be connected to the same Docker network, and the names must resolve.

---

## 13. Load Balancing with Kubernetes

Kubernetes also supports load balancing.

```text
              EXTERNAL TRAFFIC
                     |
                LOAD BALANCER
                     |
              KUBERNETES SERVICE
                     |
          ------------------------
          |          |           |
        POD 1      POD 2       POD 3
       Django     Django      Django
```

Important distinctions:

- Kubernetes Services distribute traffic among matching application endpoints.
- Nginx can be deployed as a reverse proxy and load balancer.
- An Ingress controller or Gateway implementation can route external HTTP/HTTPS traffic into the cluster.
- An external load balancer can provide the entry point into the cluster.

---

## 14. Testing Nginx Load Balancing

### Check configuration syntax

```bash
sudo nginx -t
```

### Reload Nginx

```bash
sudo systemctl reload nginx
```

### Check Nginx status

```bash
sudo systemctl status nginx
```

### Test the application

```bash
curl http://example.com
```

### Check individual backend servers

```bash
curl http://192.168.1.10:8000

curl http://192.168.1.11:8000

curl http://192.168.1.12:8000
```

### Watch access logs

```bash
sudo tail -f /var/log/nginx/access.log
```

### Watch error logs

```bash
sudo tail -f /var/log/nginx/error.log
```

---

## 15. Common Problems and Troubleshooting

### A. 502 Bad Gateway

Possible causes:

- Backend application is not running.
- Incorrect backend IP address.
- Incorrect backend port.
- Firewall is blocking communication.
- Nginx cannot connect to the backend.

Test:

```bash
curl http://192.168.1.10:8000
```

### B. 504 Gateway Timeout

Possible causes:

- Backend takes too long to respond.
- Backend is overloaded.
- Network communication is slow.
- Application is stuck.

Relevant directives:

```nginx
proxy_connect_timeout 5s;

proxy_send_timeout 60s;

proxy_read_timeout 60s;
```

### C. One Server Receives Most Requests

Possible causes:

- Other servers are unavailable.
- Different weights are configured.
- Only one backend is configured.
- The selected algorithm affects distribution.

Check your upstream configuration and backend availability.

### D. Upstream Not Found

Possible causes:

- The upstream group name is incorrect.
- The upstream file is not included.
- The upstream group is outside the `http` context.
- There is a syntax error.

Check:

```bash
sudo nginx -t
```

---

## 16. Security Best Practices

1. Do not expose backend application ports directly to the public internet.
2. Allow backend connections only from trusted networks or the load balancer.
3. Use HTTPS for public traffic.
4. Protect backend servers with firewall rules.
5. Keep Nginx updated.
6. Do not trust arbitrary client-supplied forwarding headers.
7. Monitor Nginx access and error logs.
8. Protect application secrets and database credentials.
9. Configure appropriate connection and request limits.
10. Secure communication between Nginx and backend servers where required.

---

## 17. Important Nginx Load Balancing Directives

| Directive | Purpose |
|---|---|
| `include` | Loads external configuration files. |
| `upstream` | Defines a backend server group. |
| `server` | Defines a backend server. |
| `proxy_pass` | Forwards requests to a backend or upstream group. |
| `weight` | Controls relative request distribution. |
| `least_conn` | Selects a server with fewer active connections. |
| `ip_hash` | Uses client IP for server selection. |
| `hash` | Uses a specified key for server selection. |
| `backup` | Marks a server as a backup. |
| `down` | Marks a server unavailable. |
| `max_fails` | Defines a failure threshold. |
| `fail_timeout` | Defines failure counting and temporary unavailability periods. |
| `proxy_set_header` | Sets headers forwarded to the backend. |
| `proxy_connect_timeout` | Controls connection establishment timeout. |
| `proxy_read_timeout` | Controls waiting for backend response data. |
| `proxy_send_timeout` | Controls sending request data to the backend. |

---

## 18. Final Understanding

Remember these important points:

1. Load balancing distributes incoming traffic across multiple backend servers.
2. Nginx uses the `upstream` directive to define backend server groups.
3. The `proxy_pass` directive forwards requests to those groups.
4. Round Robin is the default load-balancing algorithm.
5. Least Connections selects servers based on active connections.
6. IP Hash uses client IP addresses for server selection.
7. `include` tells Nginx where to load additional configuration files.
8. The upstream directive must be inside the `http` context.
9. Open-source Nginx supports passive failure detection.
10. Nginx Plus supports built-in active health checks.
11. Nginx can work as both a reverse proxy and a load balancer.
12. Multiple application servers need appropriate shared session, storage and database arrangements.

### The Most Important Configuration Pattern

**Upstream file:**

Location: `/etc/nginx/conf.d/backend.conf`

```nginx
upstream backend {

    server SERVER_1:PORT;

    server SERVER_2:PORT;

}
```

**Website file:**

Location: `/etc/nginx/sites-available/example.com`

```nginx
server {

    listen 80;

    server_name example.com;

    location / {

        proxy_pass http://backend;

    }

}
```

**Main configuration:**

Location: `/etc/nginx/nginx.conf`

```nginx
http {

    include /etc/nginx/conf.d/*.conf;

    include /etc/nginx/sites-enabled/*;

}
```

This is the foundation of Nginx load balancing.
