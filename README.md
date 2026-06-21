# Nginx + Docker + Certbot + HTTPS

Production-like web stack based on Docker, Nginx and Let's Encrypt.

## Features

* Docker Compose infrastructure
* Nginx web server
* HTTPS with Let's Encrypt
* Automatic certificate renewal with Certbot
* HTTP → HTTPS redirect
* Basic Authentication protection
* Dynamic DNS with DuckDNS

---

## Architecture

```text
Internet
   │
   ▼
DuckDNS Domain
   │
   ▼
Ubuntu VPS
   │
   ├── Docker
   │     ├── Nginx
   │     └── Certbot
   │
   └── Project directory
         ├── docker-compose.yml
         ├── nginx/
         └── certbot/
```

Request flow:

```text
DNS → IP → Nginx → TLS → Auth → HTML
```

---

## Project Structure

```text
nginx_first_project/
├── docker-compose.yml
├── README.md
├── .gitignore
├── nginx/
│   ├── default.conf
│   ├── html/
│   │   └── index.html
│   └── .htpasswd.example
└── certbot/
    ├── conf/
    └── www/
```

> The `certbot/conf/live`, `certbot/conf/archive`, `certbot/conf/renewal` directories and private keys are excluded from Git.

---

## Domain and DNS

This project uses DuckDNS for dynamic DNS.

Example domain:

```text
glebsnginxproject.duckdns.org
```

Check DNS resolution:

```bash
nslookup glebsnginxproject.duckdns.org
```

---

## Docker Compose

Services:

* `nginx` — web server
* `certbot` — certificate management

Main volumes:

```yaml
volumes:
  - ./nginx/html:/usr/share/nginx/html
  - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
  - ./certbot/conf:/etc/letsencrypt
  - ./certbot/www:/var/www/certbot
```

---

## Nginx Configuration

### HTTP (port 80)

* Handles ACME challenges
* Redirects all traffic to HTTPS

### HTTPS (port 443)

* Serves static content
* Uses Let's Encrypt certificates
* Protects access with Basic Authentication

---

## SSL Certificates

Certificates are issued by Certbot using the webroot method.

Generate a certificate:

```bash
docker compose run --rm certbot certonly \
  --webroot \
  --webroot-path=/var/www/certbot \
  -d your-domain.duckdns.org
```

Renew certificates:

```bash
docker compose run --rm certbot renew
```

---

## Basic Authentication

Create a password file:

```bash
htpasswd -c nginx/.htpasswd admin
```

> Do not commit `.htpasswd` to Git.

---

## Start the Project

```bash
docker compose up -d
```

Check running containers:

```bash
docker ps
```

---

## Useful Commands

Check Nginx configuration:

```bash
cat nginx/default.conf
```

Check certificates:

```bash
ls certbot/conf/live
```

View certificate information:

```bash
docker compose run --rm certbot certificates
```

Check website availability:

```bash
curl -I https://your-domain.duckdns.org
```

---

## Common Issues

### Nginx cannot find certificates

Verify volume mapping:

```yaml
./certbot/conf:/etc/letsencrypt
```

### Empty `certbot/conf`

Certificates have not been issued yet.

### Domain points to the wrong IP

Check:

* DuckDNS configuration
* Public IP address
* Port forwarding
* Firewall rules

---

## Security Notes

Never commit:

* `certbot/conf/live/`
* `certbot/conf/archive/`
* `certbot/conf/renewal/`
* `*.pem`
* `*.key`
* `nginx/.htpasswd`

---

## Tech Stack

* Ubuntu VPS
* Docker
* Docker Compose
* Nginx
* Certbot
* Let's Encrypt
* DuckDNS
