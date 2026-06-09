# Deployment Guide

This project supports three practical deployment modes:

## 1. Local Development

Use this for development on your own machine.

```bash
docker compose -f docker-compose.dev.yml up -d
```

- SQLite
- Local media storage
- Dashboard and API together

## 2. OCI HTTP Deployment

Use this for a single Oracle Cloud VM without public TLS termination inside the stack.

```bash
docker compose -f docker-compose.yml -f docker-compose.oci.yml --profile full up -d
```

- Public Traefik on port `80`
- API stays private on the Docker network
- Good for an OCI VM behind another TLS layer or for testing

## 3. OCI HTTPS Deployment

Use this for a public OCI VM with Let’s Encrypt handled by Traefik.

```bash
mkdir -p letsencrypt
touch letsencrypt/acme.json
chmod 600 letsencrypt/acme.json

export DOMAIN=api.your-domain.com
export TRAEFIK_ACME_EMAIL=admin@your-domain.com
export TRAEFIK_HTTP_BIND_IP=0.0.0.0
export TRAEFIK_HTTPS_BIND_IP=0.0.0.0
export TRAEFIK_DASHBOARD_BIND_IP=127.0.0.1
export DASHBOARD_PORT=80

docker compose -f docker-compose.yml -f docker-compose.oci.tls.yml --profile full up -d
```

- HTTP redirects to HTTPS
- Let’s Encrypt ACME HTTP-01 challenge on port `80`
- Security headers applied through Traefik
- Traefik dashboard remains local-only

## Operational Notes

- Open only the ports you need in OCI security lists or network security groups.
- For public HTTPS, allow inbound `80` and `443`.
- Keep `letsencrypt/acme.json` protected with `chmod 600`.
- Back up Docker volumes regularly, especially `openwa-data` and `postgres-data`.

## Full Documentation

- [DevOps & Infrastructure](./docs/10-devops-infrastructure.md)
- [Operational Runbooks](./docs/11-operational-runbooks.md)
- [Security Design](./docs/04-security-design.md)
