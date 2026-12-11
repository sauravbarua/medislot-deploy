# Medislot: deployment

[Français](README.md) | **English**

[![CI](https://github.com/sauravbarua/medislot-deploy/actions/workflows/ci.yml/badge.svg)](https://github.com/sauravbarua/medislot-deploy/actions/workflows/ci.yml)

This repository holds the production setup of Medislot, a French-language platform for booking doctor appointments: the Docker Compose file, the nginx configuration and the deployment workflow. It is a portfolio project: all demo clinics and doctors are fictional.

**Live demo:** https://medislot.duckdns.org

The code is in two other repositories: [medislot-api](https://github.com/sauravbarua/medislot-api) (API and worker) and [medislot-web](https://github.com/sauravbarua/medislot-web) (web app).

**Stack:** Docker Compose, nginx, Let's Encrypt (certbot), GitHub Actions, GitHub Container Registry, Ubuntu.

## Architecture

```mermaid
flowchart LR
  visitor["Browser"] -->|HTTPS| nginx["nginx (host)"]
  nginx -->|"/api/v1"| api["API"]
  nginx -->|"/"| web["Web app"]
  web -->|"Docker network"| api
  api --> postgres[("PostgreSQL")]
  api --> redis[("Redis")]
  worker["Worker"] --> redis
  worker --> postgres
  worker --> smtp["SMTP"]
```

There is a single domain name: nginx sends `/api/v1/` to the API and everything else to the web app. The browser sees one origin, so there is no CORS to configure, and cookies and Google need only one domain.

## Engineering decisions

- **nginx on the server, not in Docker:** it can serve other applications later, and certbot renews the certificate by itself.
- **Nothing exposed except nginx:** the API and the web app listen on `127.0.0.1` only. PostgreSQL and Redis open no port.
- **Public images on GHCR:** the code repositories publish `ghcr.io/sauravbarua/medislot-api` and `ghcr.io/sauravbarua/medislot-web` (tags `sha-<commit>` and `latest`). The server builds nothing.
- **Manual, reversible deployment:** a button in GitHub Actions picks the tags. Rolling back means running it again with an older tag.
- **Dedicated SSH key:** it is used only by this workflow and lives in a GitHub secret.
- **Visitor address forwarded:** nginx sends `X-Forwarded-For`, and the web app passes it on to the API for its server-side calls. Rate limits therefore count each visitor separately.
- **No AI in production:** `ASSISTANT_ENABLED` and `SEMANTIC_SEARCH_ENABLED` are `false`, because Gemini's free tier does not suit a public service in the European Economic Area (see the API README).
- **Bounded logs:** Docker keeps at most 3 files of 10 MB per service.

## Repository contents

| File                           | Purpose                                                      |
| ------------------------------ | ------------------------------------------------------------ |
| `compose.yml`                  | PostgreSQL, Redis, migrations, API, worker and web app       |
| `nginx/medislot.conf`          | nginx site (HTTP; certbot adds HTTPS on the server)          |
| `.env.example`                 | Template of the server variables, with no secret             |
| `.github/workflows/ci.yml`     | Checks that `compose.yml` is valid and variables are documented |
| `.github/workflows/deploy.yml` | Manual deployment to the server                              |

## First installation

Starting point: an Ubuntu server with Docker and the Compose plugin, ports 80 and 443 open, and a DuckDNS name pointing at the server.

1. Install nginx and certbot, and fetch this repository:

```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx
sudo mkdir -p /opt/medislot
sudo chown ubuntu:ubuntu /opt/medislot
git clone https://github.com/sauravbarua/medislot-deploy.git /opt/medislot
```

2. On your computer, copy `.env.example` to `.env`, fill in the values (see the table below), then send it to the server:

```bash
scp .env ubuntu@<server-address>:/opt/medislot/.env
ssh ubuntu@<server-address> "chmod 600 /opt/medislot/.env"
```

3. Start the containers and create the initial data (specialties, clinics, the admin and, if `DEMO_PASSWORD` is set, the demo accounts):

```bash
cd /opt/medislot
docker compose config -q
docker compose pull
docker compose up -d
docker compose run --rm --no-deps api node dist/database/seeds/seed.js
```

4. Enable nginx, then the HTTPS certificate:

```bash
sudo cp /opt/medislot/nginx/medislot.conf /etc/nginx/sites-available/medislot.conf
sudo ln -sf /etc/nginx/sites-available/medislot.conf /etc/nginx/sites-enabled/medislot.conf
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d medislot.duckdns.org -m <your-email> --agree-tos --no-eff-email --redirect
```

5. In the Google Cloud console, add the redirect URI `https://medislot.duckdns.org/auth/google/callback` to the OAuth client in use.

The seeding script never changes an existing account, so choose the passwords before the first run.

## Environment variables

They live in `/opt/medislot/.env` on the server, which is never sent to Git. Generate secrets with `openssl rand -hex 32`.

| Variable                                                                                                | Purpose                                                                    |
| ------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| `API_TAG`, `WEB_TAG`                                                                                    | Image tags. The deploy workflow updates them                               |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`                                                     | PostgreSQL database. A hex password needs no URL encoding                  |
| `DATABASE_URL`                                                                                          | `postgresql://<user>:<password>@postgres:5432/<database>`                  |
| `REDIS_URL`                                                                                             | `redis://redis:6379`                                                       |
| `NODE_ENV`, `PORT`                                                                                      | `production` and `4000`                                                    |
| `WEB_ORIGIN`                                                                                            | Public address, no trailing slash: `https://medislot.duckdns.org`          |
| `SWAGGER_ENABLED`                                                                                       | `false` in production                                                      |
| `APP_TIMEZONE`                                                                                          | Time zone of the slots (`Europe/Paris`)                                    |
| `BOOKING_HORIZON_DAYS`, `MAX_ACTIVE_APPOINTMENTS_PER_PATIENT`, `CANCELLATION_CUTOFF_HOURS`, `REMINDER_HOURS_BEFORE` | Booking, cancellation and reminder rules                                   |
| `JWT_ACCESS_SECRET`, `OTP_HMAC_SECRET`                                                                  | Random secrets of at least 32 characters                                   |
| `ACCESS_TOKEN_TTL_MINUTES`, `REFRESH_TOKEN_TTL_DAYS`, `BCRYPT_COST`                                     | Token lifetimes and hashing cost                                           |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD`                                                                         | Admin account created on the first run (at least 12 characters)            |
| `DEMO_PASSWORD`                                                                                         | Password of the demo accounts. Empty: no account is created                |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`                          | Sending emails. The sender address must be accepted by the provider        |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`                                       | Google sign-in. The redirect URI is the `/auth/google/callback` page       |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`                                  | Images for specialties, clinics and profiles                               |
| `GEMINI_API_KEY`, `GEMINI_EMBEDDING_MODEL`, `EMBEDDING_DIMENSIONS`, `GEMINI_EXTRACTION_MODEL`           | Gemini. The key stays empty while AI is off                                |
| `SEMANTIC_SEARCH_ENABLED`, `ASSISTANT_ENABLED`                                                          | AI features, `false` in production                                         |
| `ASSISTANT_MAX_INPUT_CHARS`, `ASSISTANT_RATE_PER_MINUTE`, `ASSISTANT_RATE_PER_DAY`, `ASSISTANT_GLOBAL_DAILY_CAP` | Assistant limits                                                           |

## Deploying and rolling back

The images are published by the CI of `medislot-api` and `medislot-web` on every change to `main`. To put them online:

1. On GitHub, under **Settings → Secrets and variables → Actions**, create four secrets: `VPS_HOST` (server address), `VPS_USER` (`ubuntu`), `VPS_SSH_KEY` (dedicated private key, no passphrase) and `VPS_KNOWN_HOSTS` (output of `ssh-keyscan -t ed25519 <address>`, after comparing the fingerprint with the server's).
2. Open **Actions → Deploy → Run workflow**, then choose the tags (`latest` or `sha-<7 characters>`).

The workflow updates this repository on the server, pulls the images, restarts the containers (migrations run before the API starts), waits until the API and the site respond, then tests the public address. To roll back, run it again with the `sha-` tags of the previous version, which are listed in each repository's packages.

## Backups

The host takes a daily backup of the server. For an on-demand database backup:

```bash
cd /opt/medislot
docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > backup.sql
```

To restore it into an empty database: `docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" "$POSTGRES_DB"' < backup.sql`.

## Security

- The `.env` file is never in Git (`.gitignore`) and is readable only by the server user (`chmod 600`).
- Tags typed into the workflow are checked before being sent to the server.
- The public workflow logs show no secret and no configuration.
- `httpOnly`, `SameSite=Lax` and `Secure` cookies, with HTTPS mandatory.

## Troubleshooting

| Symptom                                      | What to check                                                                           |
| -------------------------------------------- | --------------------------------------------------------------------------------------- |
| `no configuration file provided`             | Run `docker compose` commands from `/opt/medislot`                                      |
| The API restarts in a loop                   | `docker compose logs api --tail 20`: the message names the invalid variable, not its value |
| Certbot fails                                | The DuckDNS name must point at the server and port 80 must be open                      |
| Email sending refused (Gmail)                | Use an app password, and the same address in `SMTP_USER` and `MAIL_FROM`                |
| The Deploy workflow fails at the SSH step    | Check the four secrets and that the public key is in `~/.ssh/authorized_keys`           |
| The site answers 413 when uploading an image | `client_max_body_size` in `nginx/medislot.conf` must stay above 2 MB                    |
