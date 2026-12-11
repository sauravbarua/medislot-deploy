# Medislot : déploiement

**Français** | [English](README.en.md)

[![CI](https://github.com/sauravbarua/medislot-deploy/actions/workflows/ci.yml/badge.svg)](https://github.com/sauravbarua/medislot-deploy/actions/workflows/ci.yml)

Ce dépôt contient la configuration de production de Medislot, une plateforme de prise de rendez-vous médicaux en français : le fichier Docker Compose, la configuration nginx et le workflow de déploiement. Projet de portfolio : tous les cabinets et médecins de démonstration sont fictifs.

**Démo en ligne :** https://medislot.duckdns.org

Le code est dans deux autres dépôts : [medislot-api](https://github.com/sauravbarua/medislot-api) (API et worker) et [medislot-web](https://github.com/sauravbarua/medislot-web) (application web).

**Technologies :** Docker Compose, nginx, Let's Encrypt (certbot), GitHub Actions, GitHub Container Registry, Ubuntu.

## Architecture

```mermaid
flowchart LR
  visitor["Navigateur"] -->|HTTPS| nginx["nginx (hôte)"]
  nginx -->|"/api/v1"| api["API"]
  nginx -->|"/"| web["Application web"]
  web -->|"réseau Docker"| api
  api --> postgres[("PostgreSQL")]
  api --> redis[("Redis")]
  worker["Worker"] --> redis
  worker --> postgres
  worker --> smtp["SMTP"]
```

Un seul nom de domaine : nginx envoie `/api/v1/` à l'API et tout le reste à l'application web. Le navigateur ne voit qu'une origine, donc pas de CORS à configurer et un seul domaine pour les cookies et pour Google.

## Choix techniques

- **nginx sur le serveur, pas dans Docker :** il peut servir d'autres applications plus tard, et certbot renouvelle le certificat tout seul.
- **Rien d'exposé sauf nginx :** l'API et l'application web écoutent sur `127.0.0.1` seulement. PostgreSQL et Redis n'ouvrent aucun port.
- **Images publiques sur GHCR :** les dépôts de code publient `ghcr.io/sauravbarua/medislot-api` et `ghcr.io/sauravbarua/medislot-web` (étiquettes `sha-<commit>` et `latest`). Le serveur ne construit rien.
- **Déploiement manuel et réversible :** un bouton dans GitHub Actions choisit les étiquettes. Revenir en arrière, c'est relancer avec une ancienne étiquette.
- **Clé SSH dédiée :** elle ne sert qu'à ce workflow et reste dans un secret GitHub.
- **Adresse du visiteur transmise :** nginx envoie `X-Forwarded-For`, et l'application web la renvoie à l'API pour ses appels côté serveur. Les limites de débit comptent donc chaque visiteur séparément.
- **Pas d'IA en production :** `ASSISTANT_ENABLED` et `SEMANTIC_SEARCH_ENABLED` sont à `false`, car l'offre gratuite de Gemini ne convient pas à un service public dans l'Espace économique européen (voir le README de l'API).
- **Journaux limités :** Docker garde au plus 3 fichiers de 10 Mo par service.

## Contenu du dépôt

| Fichier                        | Rôle                                                        |
| ------------------------------ | ----------------------------------------------------------- |
| `compose.yml`                  | PostgreSQL, Redis, migrations, API, worker et application web |
| `nginx/medislot.conf`          | Site nginx (HTTP ; certbot ajoute HTTPS sur le serveur)     |
| `.env.example`                 | Modèle des variables du serveur, sans secret                |
| `.github/workflows/ci.yml`     | Vérifie que `compose.yml` est valide et que les variables sont documentées |
| `.github/workflows/deploy.yml` | Déploiement manuel sur le serveur                           |

## Première installation

Serveur de départ : Ubuntu avec Docker et le plugin Compose, ports 80 et 443 ouverts, un nom DuckDNS qui pointe vers le serveur.

1. Installer nginx, certbot et récupérer ce dépôt :

```bash
sudo apt update
sudo apt install -y nginx certbot python3-certbot-nginx
sudo mkdir -p /opt/medislot
sudo chown ubuntu:ubuntu /opt/medislot
git clone https://github.com/sauravbarua/medislot-deploy.git /opt/medislot
```

2. Sur votre ordinateur, copier `.env.example` en `.env`, remplir les valeurs (voir le tableau plus bas), puis l'envoyer sur le serveur :

```bash
scp .env ubuntu@<adresse-du-serveur>:/opt/medislot/.env
ssh ubuntu@<adresse-du-serveur> "chmod 600 /opt/medislot/.env"
```

3. Démarrer les conteneurs et créer les données initiales (spécialités, cabinets, administrateur et, si `DEMO_PASSWORD` est rempli, les comptes de démonstration) :

```bash
cd /opt/medislot
docker compose config -q
docker compose pull
docker compose up -d
docker compose run --rm --no-deps api node dist/database/seeds/seed.js
```

4. Activer nginx puis le certificat HTTPS :

```bash
sudo cp /opt/medislot/nginx/medislot.conf /etc/nginx/sites-available/medislot.conf
sudo ln -sf /etc/nginx/sites-available/medislot.conf /etc/nginx/sites-enabled/medislot.conf
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d medislot.duckdns.org -m <votre-email> --agree-tos --no-eff-email --redirect
```

5. Dans la console Google Cloud, ajouter l'URI de redirection `https://medislot.duckdns.org/auth/google/callback` au client OAuth utilisé.

Le script de création des données ne modifie jamais un compte existant : choisissez les mots de passe avant le premier lancement.

## Variables d'environnement

Elles se trouvent dans `/opt/medislot/.env` sur le serveur, qui n'est jamais envoyé dans Git. Les secrets se génèrent avec `openssl rand -hex 32`.

| Variable                                                                                                | Rôle                                                                      |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| `API_TAG`, `WEB_TAG`                                                                                    | Étiquettes des images. Le workflow de déploiement les met à jour          |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`                                                     | Base PostgreSQL. Le mot de passe en hexadécimal évite l'encodage d'URL    |
| `DATABASE_URL`                                                                                          | `postgresql://<utilisateur>:<mot de passe>@postgres:5432/<base>`          |
| `REDIS_URL`                                                                                             | `redis://redis:6379`                                                      |
| `NODE_ENV`, `PORT`                                                                                      | `production` et `4000`                                                    |
| `WEB_ORIGIN`                                                                                            | Adresse publique, sans barre finale : `https://medislot.duckdns.org`      |
| `SWAGGER_ENABLED`                                                                                       | `false` en production                                                     |
| `APP_TIMEZONE`                                                                                          | Fuseau horaire des créneaux (`Europe/Paris`)                              |
| `BOOKING_HORIZON_DAYS`, `MAX_ACTIVE_APPOINTMENTS_PER_PATIENT`, `CANCELLATION_CUTOFF_HOURS`, `REMINDER_HOURS_BEFORE` | Règles de réservation, d'annulation et de rappel                          |
| `JWT_ACCESS_SECRET`, `OTP_HMAC_SECRET`                                                                  | Secrets aléatoires d'au moins 32 caractères                               |
| `ACCESS_TOKEN_TTL_MINUTES`, `REFRESH_TOKEN_TTL_DAYS`, `BCRYPT_COST`                                     | Durée des jetons et coût du hachage                                       |
| `ADMIN_EMAIL`, `ADMIN_PASSWORD`                                                                         | Compte administrateur créé au premier lancement (12 caractères minimum)   |
| `DEMO_PASSWORD`                                                                                         | Mot de passe des comptes de démonstration. Vide : aucun compte créé       |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`                          | Envoi des courriels. L'adresse d'expédition doit être acceptée par le fournisseur |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`                                       | Connexion Google. L'URI de retour est la page `/auth/google/callback`     |
| `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`                                  | Images des spécialités, cabinets et profils                               |
| `GEMINI_API_KEY`, `GEMINI_EMBEDDING_MODEL`, `EMBEDDING_DIMENSIONS`, `GEMINI_EXTRACTION_MODEL`           | Gemini. La clé reste vide tant que l'IA est désactivée                    |
| `SEMANTIC_SEARCH_ENABLED`, `ASSISTANT_ENABLED`                                                          | Fonctions d'IA, `false` en production                                     |
| `ASSISTANT_MAX_INPUT_CHARS`, `ASSISTANT_RATE_PER_MINUTE`, `ASSISTANT_RATE_PER_DAY`, `ASSISTANT_GLOBAL_DAILY_CAP` | Limites de l'assistant                                                    |

## Déployer et revenir en arrière

Les images sont publiées par la CI de `medislot-api` et de `medislot-web` à chaque modification de `main`. Pour les mettre en ligne :

1. Créer sur GitHub, dans **Settings → Secrets and variables → Actions**, quatre secrets : `VPS_HOST` (adresse du serveur), `VPS_USER` (`ubuntu`), `VPS_SSH_KEY` (clé privée dédiée, sans phrase secrète) et `VPS_KNOWN_HOSTS` (résultat de `ssh-keyscan -t ed25519 <adresse>`, après avoir comparé l'empreinte avec celle du serveur).
2. Ouvrir **Actions → Deploy → Run workflow**, puis choisir les étiquettes (`latest` ou `sha-<7 caractères>`).

Le workflow met à jour ce dépôt sur le serveur, tire les images, relance les conteneurs (les migrations s'appliquent avant l'API), attend que l'API et le site répondent, puis teste l'adresse publique. Pour revenir en arrière, relancer avec les étiquettes `sha-` de la version précédente, visibles dans les paquets de chaque dépôt.

## Sauvegardes

L'hébergeur fait une sauvegarde quotidienne du serveur. Pour une sauvegarde de la base à la demande :

```bash
cd /opt/medislot
docker compose exec -T postgres sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' > sauvegarde.sql
```

Pour la restaurer dans une base vide : `docker compose exec -T postgres sh -c 'psql -U "$POSTGRES_USER" "$POSTGRES_DB"' < sauvegarde.sql`.

## Sécurité

- Le fichier `.env` n'est jamais dans Git (`.gitignore`) et n'est lisible que par l'utilisateur du serveur (`chmod 600`).
- Les étiquettes saisies dans le workflow sont vérifiées avant d'être envoyées au serveur.
- Les journaux publics du workflow n'affichent ni secret ni configuration.
- Cookies `httpOnly`, `SameSite=Lax` et `Secure`, avec HTTPS obligatoire.

## Dépannage

| Symptôme                                         | Piste                                                                                       |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| `no configuration file provided`                 | Lancer les commandes `docker compose` depuis `/opt/medislot`                                |
| L'API redémarre en boucle                        | `docker compose logs api --tail 20` : le message nomme la variable invalide, sans sa valeur |
| Certbot échoue                                   | Le nom DuckDNS doit pointer vers le serveur et le port 80 doit être ouvert                  |
| Envoi de courriel refusé (Gmail)                 | Utiliser un mot de passe d'application, et la même adresse dans `SMTP_USER` et `MAIL_FROM`  |
| Le workflow Deploy échoue à l'étape SSH          | Vérifier les quatre secrets et que la clé publique est dans `~/.ssh/authorized_keys`         |
| Le site répond 413 à l'envoi d'une image         | `client_max_body_size` dans `nginx/medislot.conf` doit rester supérieur à 2 Mo               |
