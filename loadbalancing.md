# NGINX LOAD BALANCING – COMPLETE REFERENCE GUIDE

## 1. What is Load Balancing?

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
                    |
               INTERNET
                    |
                    |
             NGINX LOAD BALANCER
                    |
          -------------------------
          |           |           |
          |           |           |
       SERVER 1    SERVER 2    SERVER 3
       Django      Django      Django
       Port 8000   Port 8000   Port 8000
```

The three servers run the same application.

Nginx decides which backend server should receive each request.

---

## 2. Why Use Nginx Load Balancing?

### A. Traffic Distribution

Distributes requests across multiple servers instead of overloading one server.

### B. High Availability

If one backend server becomes unavailable, Nginx can avoid sending traffic to it when using appropriate health-checking mechanisms.

### C. Scalability

You can add more backend servers as your application grows.

### D. Improved Resource Utilization

Multiple servers share the processing workload.

### E. Fault Tolerance

Your application can continue serving requests even when one backend server fails, provided healthy servers remain available.

---

## 3. Understanding Nginx Upstream

In Nginx, the `upstream` directive defines a group of backend servers.

The upstream group is where you specify the application servers that will receive traffic.

### Basic syntax

```nginx
upstream backend_servers {
    server 192.168.1.10:8000;
    server 192.168.1.11:8000;
    server 192.168.1.12:8000;
}
```

Explanation:

- `upstream`: Defines a group of backend servers.
- `backend_servers`: The name of the group. You choose this name.
- `server`: Specifies a backend server.
- `192.168.1.10`: IP address of the backend.
- `8000`: Port on which the application is listening.

You can use domain names instead of IP addresses when appropriate.

### Important

Defining an upstream group does not automatically send traffic to those servers.

You must use the group inside a `location` block with `proxy_pass`.

---

## 4. Configuring Nginx as a Load Balancer

Let's configure Nginx to distribute requests across three Django servers.

### Step 1: Define the upstream group

```nginx
upstream django_backend {

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000;

}
```

### Step 2: Configure the server block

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

### Complete configuration

```nginx
upstream django_backend {

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000;

}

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

### Understanding what happens

1. A client sends a request to `example.com`.
2. Nginx receives the request.
3. Nginx identifies the upstream group `django_backend`.
4. Nginx selects a backend server.
5. Nginx forwards the request.
6. The backend processes the request.
7. Nginx returns the response to the client.

---

## 5. Nginx Load Balancing Algorithms

An algorithm determines how Nginx selects a backend server.

Nginx supports several load-balancing methods.

### A. Round Robin (Default)

Round Robin distributes requests among backend servers in sequence.

Example:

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

Round Robin is the default method, so you do not need to write an additional directive.

**Use case:** When backend servers have approximately equal processing capacity.

### B. Weighted Round Robin

Weighted Round Robin allows you to assign different weights to backend servers.

A server with a higher weight receives a larger share of requests.

Example:

```nginx
upstream backend {

    server 192.168.1.10:8000 weight=5;

    server 192.168.1.11:8000 weight=3;

    server 192.168.1.12:8000 weight=1;

}
```

Explanation:

- Server 1 has weight 5.
- Server 2 has weight 3.
- Server 3 has weight 1.

The approximate distribution is:

| Server | Weight | Share |
|---|---:|---:|
| Server 1 | 5 | 55.6% |
| Server 2 | 3 | 33.3% |
| Server 3 | 1 | 11.1% |

Total weight = 9.

This does not mean every nine requests will follow an exact fixed sequence. It describes the expected distribution.

**Use case:** When your servers have different processing capacities.

### C. Least Connections

Least Connections sends a new request to the backend server with the fewest active connections.

Configuration:

```nginx
upstream backend {

    least_conn;

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000;

}
```

Explanation:

- `least_conn`: Activates the Least Connections algorithm.
- Nginx considers the number of active connections when choosing a server.

Example:

| Server | Active Connections |
|---|---:|
| Server 1 | 20 |
| Server 2 | 5 |
| Server 3 | 12 |

A new request will generally go to Server 2.

**Use case:** Applications where requests take different amounts of time to complete.

### D. IP Hash

IP Hash uses the client's IP address to determine which backend server receives the request.

Configuration:

```nginx
upstream backend {

    ip_hash;

    server 192.168.1.10:8000;

    server 192.168.1.11:8000;

    server 192.168.1.12:8000;

}
```

Explanation:

Nginx uses the client IP to calculate a server selection.

Requests from the same client IP are generally directed to the same backend while the backend group remains stable.

**Use case:** When you need some degree of client-to-server consistency.

Important: IP Hash does not guarantee that all application sessions will work correctly. Session storage should ideally be shared or stored centrally.

### E. Generic Hash

Generic Hash allows you to select a backend using a specified key.

Example:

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

**Use case:** When requests with the same key should generally reach the same backend.

---

## 6. Important Server Parameters

Nginx allows you to configure additional parameters for individual backend servers.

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

The backup server receives requests when the primary servers are unavailable according to the upstream selection rules.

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

- `max_fails=3`: Three unsuccessful attempts.
- `fail_timeout=30s`: The relevant failure window and temporary unavailable period.

Important: Passive failure detection is not the same as an independent active health check.

---

## 7. Health Checks

A health check determines whether a backend server is available to receive requests.

There are two important concepts.

### A. Passive Health Checks

Open-source Nginx supports passive failure detection.

Nginx observes failures during actual requests.

Example:

```nginx
upstream backend {

    server 192.168.1.10:8000 max_fails=3 fail_timeout=30s;

    server 192.168.1.11:8000 max_fails=3 fail_timeout=30s;

}
```

Nginx uses failed communication attempts to determine whether a server should temporarily be avoided.

### B. Active Health Checks

Active health checks send separate requests to backend servers to test their availability.

For example:

```text
Nginx
  |
  |---- Health check ----> Server 1
  |
  |---- Health check ----> Server 2
  |
  |---- Health check ----> Server 3
```

Active health checks are available in Nginx Plus, but are not a standard built-in feature of the free Nginx Open Source version.

You can also use external monitoring systems to check backend health.

---

## 8. Important Proxy Headers

When Nginx acts as a reverse proxy or load balancer, it is important to preserve information about the original client request.

### Host

```nginx
proxy_set_header Host $host;
```

Preserves the original hostname requested by the client.

### X-Real-IP

```nginx
proxy_set_header X-Real-IP $remote_addr;
```

Passes the client IP address as seen by Nginx.

### X-Forwarded-For

```nginx
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

Maintains a list of client and proxy IP addresses in the forwarding chain.

### X-Forwarded-Proto

```nginx
proxy_set_header X-Forwarded-Proto $scheme;
```

Indicates whether the original connection to Nginx used HTTP or HTTPS.

These headers are particularly important when deploying Django applications behind Nginx.

Only trust forwarded headers from known and trusted proxies.

---

## 9. Load Balancing with HTTPS

You can configure Nginx to terminate HTTPS connections and distribute requests to backend servers.

Example:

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

Explanation:

1. HTTP requests arrive on port 80.
2. Nginx redirects them to HTTPS.
3. HTTPS requests arrive on port 443.
4. Nginx decrypts the client connection.
5. Nginx distributes the requests to the backend servers.

This example uses HTTP between Nginx and the backend servers. For sensitive environments, consider securing that internal connection with HTTPS or another protected network transport.

---

## 10. Load Balancing and Sticky Sessions

A sticky session means a client is repeatedly directed to the same backend server.

For example:

```text
Client A ---> Server 1
Client B ---> Server 2
Client C ---> Server 3
```

If Client A makes another request, the system attempts to direct that client to Server 1.

IP Hash provides a basic form of persistence.

Nginx Plus also supports more advanced session persistence options.

### Why are sticky sessions sometimes needed?

Some applications store session information locally on individual application servers.

If a client moves between servers, the new server might not know the client's session.

A better architecture is often to store sessions in a shared location, such as Redis or a database, rather than depending on sticky sessions.

---

## 11. Load Balancing vs Reverse Proxy

These concepts are related but different.

| Reverse Proxy | Load Balancer |
|---|---|
| Receives requests on behalf of backend servers. | Distributes requests across backend servers. |
| Can forward traffic to one backend. | Normally works with multiple backends. |
| Can provide SSL termination. | Can provide traffic distribution. |
| Can provide caching and security features. | Can provide backend selection and availability features. |

Nginx can perform both functions simultaneously.

---

## 12. Testing Your Load Balancer

After configuring Nginx, test your configuration.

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

### Watch Nginx logs

Access log:

```bash
sudo tail -f /var/log/nginx/access.log
```

Error log:

```bash
sudo tail -f /var/log/nginx/error.log
```

### Check individual backend servers

```bash
curl http://192.168.1.10:8000
```

```bash
curl http://192.168.1.11:8000
```

```bash
curl http://192.168.1.12:8000
```

These tests help you confirm that the backend servers are reachable.

---

## 13. Common Problems and Troubleshooting

### A. 502 Bad Gateway

Possible causes:

- Backend application is not running.
- Incorrect backend IP address.
- Incorrect backend port.
- Firewall is blocking the connection.
- Nginx cannot connect to the backend.

Check:

```bash
sudo systemctl status nginx
```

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

These control different proxy communication timeouts. They are not a replacement for fixing a slow application.

### C. One Server Receives All Requests

Possible causes:

- Only one backend is configured.
- Other servers are unavailable.
- A server has a much higher weight.
- The selected algorithm is not distributing traffic as expected.

Check the upstream configuration and backend availability.

---

## 14. Security Best Practices

1. Do not expose backend application ports directly to the public internet.
2. Allow backend connections only from trusted networks or the load balancer.
3. Use HTTPS for public traffic.
4. Protect backend servers with firewall rules.
5. Keep Nginx updated.
6. Do not trust arbitrary client-supplied forwarding headers.
7. Monitor Nginx access and error logs.
8. Protect application secrets and database credentials.
9. Configure appropriate connection and request limits.
10. Use secure communication between backend servers and the load balancer where required.

---

## 15. Nginx Load Balancer and Docker

Nginx can also distribute requests among application containers.

Example:

```text
                INTERNET
                    |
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

When containers are used, you can configure Nginx to communicate with them through Docker networking.

Example upstream:

```nginx
upstream django_backend {

    server django1:8000;

    server django2:8000;

    server django3:8000;

}
```

Here, `django1`, `django2`, and `django3` are Docker network service or container DNS names.

They must be resolvable from the Nginx container.

---

## 16. Nginx Load Balancing and Kubernetes

Kubernetes also supports load balancing.

A Kubernetes Service distributes traffic among matching healthy application endpoints.

For example:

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

Important distinction:

- Nginx can be deployed as a reverse proxy and load balancer.
- Kubernetes Services provide internal service discovery and traffic distribution.
- An Ingress controller or Gateway implementation can route external HTTP/HTTPS traffic into the cluster.
- A cloud or external load balancer can provide the entry point into the cluster.

---

## 17. Summary of Important Directives

| Directive | Purpose |
|---|---|
| `upstream` | Defines a backend server group. |
| `server` | Defines a backend server. |
| `proxy_pass` | Forwards requests to an upstream group or backend. |
| `weight` | Controls relative request distribution. |
| `least_conn` | Selects a server with fewer active connections. |
| `ip_hash` | Uses the client IP for server selection. |
| `hash` | Uses a specified key for server selection. |
| `backup` | Marks a server as a backup. |
| `down` | Marks a server unavailable. |
| `max_fails` | Defines the failure threshold. |
| `fail_timeout` | Defines the failure counting and temporary unavailable period. |
| `proxy_set_header` | Sets headers forwarded to the backend. |
| `proxy_connect_timeout` | Controls connection establishment timeout. |
| `proxy_read_timeout` | Controls waiting for backend response data. |
| `proxy_send_timeout` | Controls sending request data to the backend. |

---

## 18. Final Understanding

Remember these important points:

1. A load balancer distributes incoming traffic across multiple backend servers.
2. Nginx uses the `upstream` directive to define backend server groups.
3. The `proxy_pass` directive forwards requests to those groups.
4. Round Robin is the default load-balancing method.
5. Least Connections selects servers based on active connections.
6. IP Hash uses client IP addresses for server selection.
7. Passive health checks are available in Nginx Open Source.
8. Active health checks are a feature of Nginx Plus.
9. Nginx can work as both a reverse proxy and a load balancer.
10. Multiple application servers need appropriate shared session, storage and database arrangements.

**The most important configuration pattern to remember:**

```nginx
upstream backend {

    server SERVER_1:PORT;

    server SERVER_2:PORT;

}

server {

    listen 80;

    location / {

        proxy_pass http://backend;

    }

}
```

This is the foundation of Nginx load balancing.
