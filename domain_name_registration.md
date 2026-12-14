# Domain Name Registration

## 1. What is a domain name?

A **domain name** is a human-readable name used to identify a website or internet service.

Computers use IP addresses to communicate, but people can remember names more easily.

Example:

```text
Domain name: me.org
IP address:  203.0.113.10
```

When someone visits `https://me.org`, DNS helps locate the server associated with that name.

> The IP address above is an example address, not a real hosting address.

## 2. Meaning of the important terms

### Domain name

The complete name used to reach a website or service, for example `me.org`.

### TLD (Top-Level Domain)

The ending of a domain name.

Examples:

- `.com`
- `.org`
- `.net`
- `.cm`

### Registry

An organization responsible for maintaining the official database of domain names under a particular top-level domain.

For example, **Public Interest Registry (PIR)** operates the `.org` registry.

### Registrar

A company authorized to process domain registrations. You normally visit a registrar to search for and register a domain.

Examples:

- Namecheap
- GoDaddy
- Porkbun
- Cloudflare Registrar

### Registrant

The person or organization registering a domain name. If you register `me.org`, you are the registrant.

### ICANN

The Internet Corporation for Assigned Names and Numbers coordinates important parts of the global domain name system and accredits registrars for generic top-level domains. It does not normally sell domain names directly to the public.

### IANA

The Internet Assigned Numbers Authority coordinates technical internet resources, including the DNS root zone, IP address allocations and protocol parameters.

### DNS (Domain Name System)

DNS is the system that helps translate domain names into information computers use to locate internet services, such as IP addresses.

### Nameserver

A server that provides DNS information for a domain. Your domain's nameservers identify where its DNS zone is managed.

### Subdomain

A name created under a domain you control.

Examples:

- `www.me.org`
- `api.me.org`
- `admin.me.org`

You do not normally register each subdomain separately. You create the required DNS records for them.

## 3. How registry, registrar and registrant relate

Example: you want to register `me.org`.

1. **Registrant:** You decide that you want the domain `me.org`.
2. **Registrar:** You visit a registrar, search for `me.org` and submit a registration.
3. **Registry:** The registrar sends the registration request to the `.org` registry.
4. **Registry database:** The registry records the domain registration and the registrar responsible for it.
5. **DNS configuration:** You configure nameservers and DNS records using your DNS provider.

In short:

| Term | Meaning | Example in this situation |
|---|---|---|
| Registrant | Person or organization registering the domain | You |
| Registrar | Company that processes the registration | Namecheap |
| Registry | Operator of the TLD's official registration database | Public Interest Registry for `.org` |
| ICANN | Coordinates important parts of the domain name system | ICANN |
| IANA | Coordinates technical internet resources, including the DNS root zone | IANA |

## 4. Practical example: registering `me.org`

### Step 1: Choose a registrar

Visit a domain registrar, for example:

- https://www.namecheap.com/
- https://porkbun.com/
- https://www.godaddy.com/
- https://www.cloudflare.com/products/registrar/

### Step 2: Search for the domain

Enter:

```text
me.org
```

The registrar checks whether the domain is available for registration.

If it is available, you can continue. If another person has already registered it, you generally cannot register the same name under the same TLD unless it becomes available.

### Step 3: Submit the registration

Choose the registration period, provide the required registrant contact information, review the price and renewal terms, and complete payment.

The registrar processes the request with the `.org` registry.

### Step 4: Configure nameservers

Your registrar may provide DNS management, or you may use a separate DNS provider.

Nameservers tell the DNS system which provider is authoritative for your domain's DNS records.

### Step 5: Add DNS records

For example, if your hosting provider gives you the server IP address `203.0.113.10`, your DNS records might look like this:

| Type | Name | Example value | Purpose |
|---|---|---|---|
| A | `@` | `203.0.113.10` | Points the main domain to an IPv4 address |
| A | `www` | `203.0.113.10` | Points `www.me.org` to the server |
| A | `api` | `203.0.113.10` | Points `api.me.org` to the server |
| MX | `@` | Mail provider's mail server | Directs email delivery |
| TXT | `@` | Provider-supplied verification text | Domain verification or other text-based DNS information |

The IP address and mail values above are examples only. Use the exact values supplied by your hosting or email provider.

### Step 6: Configure your web server

After DNS is configured, your web server (such as Nginx or Apache) can route requests to the correct application.

Example:

```text
https://me.org       -> React frontend
https://api.me.org   -> Django REST API or FastAPI
https://admin.me.org -> Administration frontend
```

DNS directs the names to the server. Nginx or Apache then decides which application should handle each request.

## 5. Do subdomains require separate registration?

Normally, no.

If you register `me.org`, you can create subdomains under it by adding the appropriate DNS records.

| Name | Separate registration? |
|---|---|
| `me.org` | Yes |
| `www.me.org` | No |
| `api.me.org` | No |
| `admin.me.org` | No |
| `blog.me.org` | No |

You may still need to configure each subdomain in your DNS provider and web server. You may also need an SSL/TLS certificate covering the names you use.

## 6. Important things to remember

1. A **registrar** is where you normally register a domain.
2. A **registry** maintains the official registration database for a top-level domain.
3. A **registrant** is the person or organization registering the domain.
4. Domain registration is usually for a limited period, such as one year or more. Renew it before expiry to keep the registration.
5. Registering a domain does not automatically give you web hosting, a VPS, email hosting or an API server.
6. DNS records connect your domain and subdomains to internet services.
7. You can use a different provider for domain registration, DNS management, web hosting and email hosting.

## 7. Quick summary

```text
You
 |
 | Register a domain through
 v
Registrar
 |
 | Sends registration to
 v
Registry
 |
 | Maintains the domain registration
 v
Domain: me.org

You then configure DNS and hosting:

me.org       -> Website
api.me.org   -> Backend API
admin.me.org -> Admin application
```

## 8. Useful official references

- ICANN: https://www.icann.org/
- ICANN registration information: https://www.icann.org/resources/pages/domain-name-registration-process-2017-06-20-en
- IANA Root Zone Database: https://www.iana.org/domains/root/db
- Public Interest Registry (`.org`): https://pir.org/
