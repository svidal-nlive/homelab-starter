- External network required (run once):
  docker network create web

- Bring up Traefik:
  docker compose -f proxy/traefik/docker-compose.yml --env-file ../../.env up -d

- Dashboard: https://traefik.example.com (adjust domain). Secured via basic auth (see middlewares.yml). Replace the hash before production.
