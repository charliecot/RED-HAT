# OpenSSL and Certbot – Installation, Usage and Differences

## 1. Introduction

OpenSSL and Certbot are tools used to configure HTTPS (HTTP over TLS) for websites and other services.

- **OpenSSL:** A cryptographic toolkit used to generate private keys, create self-signed certificates, generate Certificate Signing Requests (CSRs), inspect certificates and test TLS connections.
- **Certbot:** A tool that automates obtaining and renewing publicly trusted TLS certificates, commonly from Let's Encrypt.

Neither tool is the TLS protocol itself.

---

# PART 1: OPENSSL

## 2. What is OpenSSL?

OpenSSL is an open-source cryptographic toolkit and software library.

It is used for:

1. Generating private and public keys.
2. Creating self-signed certificates.
3. Generating Certificate Signing Requests (CSRs).
4. Inspecting certificates.
5. Verifying certificate chains.
6. Testing TLS connections.
7. Working with cryptographic hashes and encryption.

## 3. Installing OpenSSL

On Ubuntu/Debian:

```bash
sudo apt update
sudo apt install openssl
```

Check the installed version:

```bash
openssl version
```

Display help:

```bash
openssl help
```

## 4. Important certificate concepts

| Term | Meaning |
|---|---|
| Private key | Secret key kept by the server. |
| Public key | Public part of an asymmetric key pair. |
| Certificate | Digital document associating a public key with an identity. |
| Self-signed certificate | Certificate signed using its own private key. |
| CA | Certificate Authority that issues certificates. |
| CSR | Certificate Signing Request submitted to a CA. |
| X.509 | Standard format used for digital certificates. |
| TLS | Protocol that protects network communication. |

## 5. Generate a private key

Create a directory:

```bash
mkdir -p ~/tls-lab
cd ~/tls-lab
```

Generate an RSA private key:

```bash
openssl genpkey -algorithm RSA \
-pkeyopt rsa_keygen_bits:2048 \
-out server.key
```

Explanation:

- `genpkey`: Generates a private key.
- `-algorithm RSA`: Specifies RSA.
- `rsa_keygen_bits:2048`: Generates a 2048-bit key.
- `-out server.key`: Saves the private key.

Protect the private key:

```bash
chmod 600 server.key
```

Never share your private key or place it inside a public web directory.

## 6. Generate a self-signed certificate

A self-signed certificate is a certificate that you create and sign yourself.

Example for local testing:

```bash
openssl req -x509 -new \
-key server.key \
-out server.crt \
-days 365 \
-sha256 \
-subj "/CN=localhost" \
-addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

Explanation:

| Option | Meaning |
|---|---|
| `req` | Works with certificate requests. |
| `-x509` | Generates a self-signed X.509 certificate. |
| `-new` | Creates a new request/certificate. |
| `-key` | Specifies the private key. |
| `-out` | Specifies where to save the certificate. |
| `-days 365` | Certificate validity period. |
| `-sha256` | Uses SHA-256 for the signature. |
| `-subj` | Specifies certificate identity information. |
| `-addext` | Adds certificate extensions, such as SAN. |

This creates:

```text
server.key  -> Private key
server.crt  -> Self-signed certificate
```

The example is for localhost, not `me.org`.

## 7. Create a Certificate Signing Request (CSR)

A CSR is a request submitted to a Certificate Authority when you want it to issue a certificate.

Generate one:

```bash
openssl req -new \
-key server.key \
-out server.csr \
-subj "/CN=me.org" \
-addext "subjectAltName=DNS:me.org,DNS:www.me.org"
```

Explanation:

- `-new`: Creates a new request.
- `-key`: Uses your private key.
- `-out`: Saves the CSR.
- `-subj`: Specifies the requested identity.
- `-addext`: Adds Subject Alternative Names.

You submit the CSR to the Certificate Authority.

Remember: You submit the CSR, not your private key.

## 8. Inspect a certificate

Display certificate details:

```bash
openssl x509 -in server.crt -text -noout
```

Display validity dates:

```bash
openssl x509 -in server.crt -noout -dates
```

Display issuer and subject:

```bash
openssl x509 -in server.crt -noout -subject -issuer
```

For a self-signed certificate, the issuer and subject are generally the same.

## 9. Test a TLS connection

OpenSSL can test an HTTPS connection.

```bash
openssl s_client -connect localhost:443 -servername localhost
```

Explanation:

- `s_client`: Starts a TLS client for testing.
- `-connect`: Specifies the server and port.
- `-servername`: Sends the hostname through Server Name Indication (SNI).

For a public website:

```bash
openssl s_client -connect example.com:443 \
-servername example.com \
-verify_return_error
```

This helps troubleshoot TLS connections and certificate verification.

---

# PART 2: CERTBOT

## 10. What is Certbot?

Certbot is a tool that automates obtaining and renewing TLS certificates.

It commonly works with Let's Encrypt, a publicly trusted Certificate Authority.

Certbot can:

1. Obtain certificates.
2. Verify control of a domain using ACME challenges.
3. Configure Apache or Nginx.
4. Install certificates.
5. Renew certificates automatically when due.

Important: Certbot does not register domain names or provide web hosting.

## 11. Requirements before using Certbot

Suppose you have registered:

```text
me.org
```

Before requesting a certificate:

1. Your domain must be registered.
2. Your DNS records must point to your server.
3. Your server must be reachable for the selected validation method.
4. For HTTP-01 validation, inbound port 80 must be accessible.
5. Your Apache or Nginx configuration should be prepared.

Example DNS records:

| Type | Name | Value |
|---|---|---|
| A | @ | Your server public IP |
| A | www | Your server public IP |

Use your actual server IP address.

## 12. Installing Certbot

### Ubuntu/Debian with Apache

```bash
sudo apt update
sudo apt install certbot python3-certbot-apache
```

### Ubuntu/Debian with Nginx

```bash
sudo apt update
sudo apt install certbot python3-certbot-nginx
```

Check installation:

```bash
certbot --version
```

Installation methods can differ between operating-system versions. Consult the official Certbot installation instructions for your distribution.

## 13. Obtain a certificate for Apache

If Apache is installed and configured for your domain:

```bash
sudo certbot --apache -d me.org -d www.me.org
```

Explanation:

- `certbot`: Runs Certbot.
- `--apache`: Uses the Apache plugin.
- `-d me.org`: Requests a certificate for the main domain.
- `-d www.me.org`: Includes the www subdomain.

Certbot may ask you for an email address and agreement to the terms.

It can also configure Apache to redirect HTTP traffic to HTTPS.

## 14. Obtain a certificate for Nginx

If you are using Nginx:

```bash
sudo certbot --nginx -d me.org -d www.me.org
```

The Nginx plugin obtains and installs the certificate and can update the Nginx configuration.

## 15. Obtain a certificate without automatically configuring Apache or Nginx

Sometimes you want Certbot to obtain the certificate but prefer to configure your web server manually.

Use `certonly`:

```bash
sudo certbot certonly --webroot \
-w /var/www/html \
-d me.org \
-d www.me.org
```

Explanation:

- `certonly`: Obtains a certificate without installing it into the web-server configuration.
- `--webroot`: Uses your existing website directory for domain validation.
- `-w`: Specifies the website root directory.
- `-d`: Specifies the domain names.

The webroot must be the actual directory served by your website, and the ACME challenge must be reachable.

## 16. Where Certbot stores certificates

Certbot commonly stores its files under:

```text
/etc/letsencrypt/
```

Important paths:

```text
/etc/letsencrypt/live/me.org/fullchain.pem
/etc/letsencrypt/live/me.org/privkey.pem
/etc/letsencrypt/archive/
/etc/letsencrypt/renewal/
```

Meaning:

| Path | Purpose |
|---|---|
| `live/` | Current certificate and key paths. |
| `fullchain.pem` | Website certificate and intermediate certificates. |
| `privkey.pem` | Private key. |
| `archive/` | Versioned certificate files. |
| `renewal/` | Renewal configuration. |

Protect `privkey.pem`. Never expose it publicly.

## 17. Check your certificates

List certificates managed by Certbot:

```bash
sudo certbot certificates
```

This displays information such as:

- Certificate name.
- Domains covered.
- Expiration date.
- Certificate and private key paths.

## 18. Renew certificates

Let's Encrypt certificates have a limited validity period.

Certbot can renew them automatically when due.

Test renewal:

```bash
sudo certbot renew --dry-run
```

Perform renewal when due:

```bash
sudo certbot renew
```

Check whether a Certbot systemd timer is active:

```bash
systemctl list-timers | grep certbot
```

Do not assume automatic renewal is working without testing it.

---

# PART 3: DIFFERENCES BETWEEN OPENSSL AND CERTBOT

## 19. Main differences

| Feature | OpenSSL | Certbot |
|---|---|---|
| Main purpose | Cryptographic toolkit | Certificate automation |
| Generates private keys | Yes | Can generate/manage keys during issuance |
| Creates self-signed certificates | Yes | Not its normal purpose |
| Creates CSRs | Yes | Handles certificate requests in its workflow |
| Obtains Let's Encrypt certificates | Not by itself | Yes |
| Automatic renewal | Not built in as a certificate-management workflow | Yes |
| Inspects certificates | Yes | Displays certificates it manages |
| Tests TLS connections | Yes | Not its main purpose |
| Configures Apache | No automatic integration | Yes, with Apache plugin |
| Configures Nginx | No automatic integration | Yes, with Nginx plugin |
| Registers domains | No | No |
| Provides hosting | No | No |

## 20. Self-signed certificate versus CA-signed certificate

### A. Self-signed certificate

```text
Your server
     |
     v
Generate private key
     |
     v
Create certificate
     |
     v
Sign certificate using your own key
     |
     v
Self-signed certificate
```

The certificate can still encrypt communication.

However, browsers normally display a security warning because they do not automatically trust your self-signed certificate.

Common uses:

- Local development.
- Testing HTTPS.
- Private laboratory environments.
- Internal systems where a private CA is configured.

### B. CA-signed certificate

```text
Your server
     |
     v
Generate private key and CSR
     |
     v
Submit request to Certificate Authority
     |
     v
CA validates domain control
     |
     v
CA issues certificate
     |
     v
Browser verifies certificate chain
     |
     v
Trusted HTTPS connection
```

Common uses:

- Public websites.
- E-commerce websites.
- Public APIs.
- Production web applications.

A browser normally trusts the certificate when its chain is valid, its hostname matches, and it is within its validity period.

---

# PART 4: WHICH ONE SHOULD YOU USE?

## 21. When to use OpenSSL

Use OpenSSL when:

- Learning public-key cryptography.
- Generating private keys.
- Creating self-signed certificates.
- Creating CSRs.
- Inspecting certificates.
- Testing TLS connections.
- Working with private Certificate Authorities.

## 22. When to use Certbot

Use Certbot when:

- Hosting a public website.
- You want a trusted HTTPS certificate.
- You want automatic certificate renewal.
- You are using Apache or Nginx.
- You want to obtain certificates from Let's Encrypt.

## 23. Practical example for your domain

Suppose you register:

```text
me.org
```

You host:

```text
me.org       -> React frontend
api.me.org   -> Django REST API
admin.me.org -> Administration frontend
```

You can obtain certificates covering these names:

```bash
sudo certbot --apache \
-d me.org \
-d www.me.org \
-d api.me.org \
-d admin.me.org
```

Before running this command, make sure all requested names are configured in DNS and can pass the selected domain validation method.

One certificate can cover multiple domain names through Subject Alternative Names (SANs).

Alternatively, you can request separate certificates for each service.

---

# PART 5: QUICK COMMAND REFERENCE

## OpenSSL

```bash
# Install
sudo apt update
sudo apt install openssl

# Check version
openssl version

# Generate RSA private key
openssl genpkey -algorithm RSA \
-pkeyopt rsa_keygen_bits:2048 \
-out server.key

# Create self-signed certificate for localhost
openssl req -x509 -new \
-key server.key \
-out server.crt \
-days 365 \
-sha256 \
-subj "/CN=localhost" \
-addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

# Inspect certificate
openssl x509 -in server.crt -text -noout

# Generate CSR
openssl req -new -key server.key -out server.csr

# Test TLS connection
openssl s_client -connect example.com:443 \
-servername example.com
```

## Certbot

```bash
# Install for Apache
sudo apt update
sudo apt install certbot python3-certbot-apache

# Obtain certificate for Apache
sudo certbot --apache -d me.org -d www.me.org

# List certificates
sudo certbot certificates

# Test renewal
sudo certbot renew --dry-run

# Renew certificates when due
sudo certbot renew
```

---

# PART 6: SECURITY PRACTICES

1. Keep private keys secret.
2. Use appropriate file permissions for private keys.
3. Do not store private keys in public web directories.
4. Use HTTPS for websites that use HTTP Basic Authentication.
5. Use publicly trusted CA certificates for public websites.
6. Use self-signed certificates for controlled testing, not as a substitute for publicly trusted certificates.
7. Test Certbot renewal before relying on automatic renewal.
8. Ensure DNS records point to the correct server.
9. Do not disable certificate verification just to hide certificate errors.
10. Protect certificate backups and private keys.

## 24. Final summary

**OpenSSL:**
- Generates private keys.
- Creates self-signed certificates.
- Generates CSRs.
- Inspects certificates.
- Tests TLS connections.

**Certbot:**
- Obtains publicly trusted certificates.
- Works with Let's Encrypt.
- Integrates with Apache and Nginx.
- Automates certificate renewal.

**The key difference:**

OpenSSL gives you tools to create and manage cryptographic keys and certificates. Certbot automates obtaining and renewing certificates from a Certificate Authority.

For your public domain `me.org`, use Certbot for HTTPS. Use OpenSSL to learn how certificates work and to perform certificate inspection and testing.
