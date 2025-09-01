# Homelab Starter: Traefik (HTTP challenge), WordPress, Mailu, Restic

This repository bootstraps a small self‑hosted stack:

* Traefik reverse proxy (existing configuration reused, HTTP challenge)
* One WordPress site (example.com) fronted by Nginx + php-fpm
* Mailu mail server (web admin + webmail proxied by Traefik; mail ports exposed directly)
* Restic automated backups to S3-compatible storage (WordPress + Mailu volumes + Traefik ACME state)

> The original plan used a Cloudflare DNS challenge. Here we intentionally reuse the already existing Traefik setup you had (HTTP challenge, resolver `letsencrypt`). If you later need wildcard certs, you can migrate to DNS challenge with minimal changes.

## Layout

```
.env                     # Global basics (domain, timezone, ACME email)
proxy/traefik/           # Traefik (copied & slightly sanitized from existing setup)
sites/example.com/       # WordPress site stack
mail/                    # Mailu stack
backups/                 # Restic backup service
```

## Prerequisites

* Docker & Docker Compose plugin installed.
* Public DNS records for your domain pointing to this host (see below).

## DNS Records

| Type | Name              | Value (example)            | Notes                            |
|------|-------------------|----------------------------|----------------------------------|
| A/AAAA | example.com      | <YOUR_SERVER_IP>           | Root site                        |
| A/AAAA | www.example.com  | <YOUR_SERVER_IP>           | Optional www                     |
| A/AAAA | traefik.example.com | <YOUR_SERVER_IP>        | Traefik dashboard (optional)     |
| A/AAAA | mail.example.com | <YOUR_SERVER_IP>           | Mail + webmail/admin             |
| MX   | example.com       | mail.example.com (prio 10) | Mail routing                     |
| TXT  | example.com       | v=spf1 mx -all             | Basic SPF                        |

Add DKIM & DMARC after Mailu generates the keys in the admin UI. Also set reverse DNS (PTR) of the server IP to `mail.example.com` with your provider.

## 1. Traefik

Edit `proxy/traefik/traefik.yml` if you want to change the ACME email (or update `.env` then edit the file—static file doesn’t auto-expand environment variables). Replace `example.com` in labels if you changed `TOP_DOMAIN`.

Create the external network Traefik expects (only once):

```bash
docker network create web
```

Bring up Traefik:

```bash
docker compose -f proxy/traefik/docker-compose.yml --env-file ./.env up -d
```

The dashboard will be at `https://traefik.example.com` (after you adjust domain + create DNS). Basic auth user/pass is defined in `middlewares.yml` (user `admin`). Change the htpasswd hash before exposing publicly.

## 2. WordPress Site

```bash
cd sites/example.com
cp .env .env.local  # (optional) customize secrets locally
edit .env           # set DB passwords
docker compose --env-file ./.env up -d
```

Visit `https://example.com` to finish the installer.

## 3. Mailu

```bash
cd mail
edit mailu.env  # set DOMAIN, HOSTNAMES, SECRET_KEY (openssl rand -hex 32)
docker compose up -d
```

Then open `https://mail.example.com` to configure domains, users, DKIM, etc.

## 4. Backups (Restic)

```bash
cd backups
edit .env   # fill S3/B2 credentials and repository
docker compose --env-file ./.env up -d
```

The first run initializes the repository and performs a snapshot. Logs are visible with `docker logs -f backups-restic-1` (container name may vary).

### Backup Contents

* WordPress HTML + DB data directory (raw MariaDB files; for strict consistency you can add a mysqldump sidecar writing to a mounted folder, then include that folder in backups)
* Mailu data/state/filter volumes
* Traefik ACME JSON (certificate store)

## Migrating to DNS (Wildcard) Certificates Later

1. Switch ACME resolver in `traefik.yml` to use `dnsChallenge` with your provider.
2. Add required environment variable(s) (e.g., Cloudflare token) to the Traefik service.
3. Update compose labels that reference `letsencrypt` if you rename the resolver.

## Using Traefik Certs for Mail Protocols

Add a certs-dumper sidecar exporting PEMs to a shared volume mounted into Mailu (`front` and `admin`) and set `TLS_FLAVOR=cert` in `mailu.env`. (See comments in `mailu.env`).

## Security To‑Dos

* Rotate all placeholder passwords/secrets.
* Replace basic auth hash (`middlewares.yml`).
* Limit SSH & firewall only required ports (80/443 + mail ports + SSH).
* Consider fail2ban or crowdsec for additional protection.

## License

MIT (adjust as desired).
