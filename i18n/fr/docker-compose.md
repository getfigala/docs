---
description: Transformez un docker-compose.yml en figala.toml et déployez-le : les conteneurs comme services, Postgres, MariaDB ou Redis comme base de données managée, les mots de passe comme références, et une liste de ce qui n'a pas d'équivalent.
nav: Déployer depuis Docker Compose
updated: 2026-12-23
source: docker-compose.md
source_hash: 0931256b62b25dd6
translation: machine
---
# Déployer à partir d'un fichier Docker Compose

Figala lit votre `docker-compose.yml` et écrit le [`figala.toml`](/docs/figala-toml) correspondant. Vous vérifiez le fichier,
puis vous le déployez. La conversion ne crée rien et ne nécessite aucun compte.

```bash
curl --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app"
```

La réponse contient le fichier dans `data.toml`, ce qu'il faut savoir à son sujet dans `data.notes`, et les variables que vous devez définir
vous-même dans `data.set_after`. Pour écrire le fichier en une seule étape :

```bash
curl -s --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app" | jq -r .data.toml > figala.toml
```

Avec la CLI (0.3.0 ou plus récente), l'équivalent est `figala init` dans le dossier du fichier Compose, ou
`figala init --from docker-compose.prod.yml` pour un autre fichier. Un agent connecté au serveur MCP appelle
`validate_config` avec le texte du fichier dans `compose`.

## Correspondances

| Dans Compose | Sur Figala |
|---|---|
| un service avec `ports` | un service public avec sa propre adresse HTTPS |
| un service sans `ports` | un worker, accessible uniquement à l'intérieur du projet sous son propre nom |
| `build` | le même Dockerfile, dont le build se fait sur Figala |
| `image` | la même image ; la note vous avertit si le tag est absent ou s'il s'agit de `latest` |
| le conteneur `postgres`, `mariadb` ou `mysql` | la [base de données](/docs/databases) managée du projet, avec des sauvegardes |
| `redis` ou `valkey` à côté de celui-ci | un conteneur à l'intérieur du projet ; la base de données managée s'il n'y en a pas d'autre |
| `DATABASE_URL`, `DB_HOST`, `DB_USER`, `DB_PASSWORD` et les variables du même type | des références à la base de données managée : `${{db.DATABASE_URL}}`, `${{db.PGHOST}}` |
| `SECRET_KEY`, `JWT_SECRET` et les chaînes aléatoires similaires | un secret généré, partagé par les services qui le partageaient |
| les autres mots de passe et clés d'API | omis et listés : vous les définissez avec `figala env set` |
| `http://localhost:8000` pour un port publié | l'adresse publique de ce service : `${{web.PUBLIC_URL}}` |
| un volume nommé, ou un dossier monté depuis l'hôte | un volume ; le contenu n'est pas copié |
| un service de migration à exécution unique avec la même image | `predeploy` : il s'exécute une fois avant chaque nouvelle version |
| Traefik, nginx-proxy, Certbot, Watchtower, pgAdmin, Mailpit | omis : la plateforme se charge de ce travail |

Aucun mot de passe du fichier Compose ne se retrouve dans `figala.toml` ni dans la réponse.

## Un exemple

```yaml docker-compose.yml
services:
  web:
    build: .
    ports: ["8000:8000"]
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
      REDIS_URL: redis://cache:6379/0
      SECRET_KEY: change-me
      STRIPE_API_KEY: ${STRIPE_API_KEY}
      SITE_URL: http://localhost:8000
  worker:
    build: .
    command: celery -A app worker
    environment:
      DATABASE_URL: postgres://app:secret@db:5432/app
      REDIS_URL: redis://cache:6379/0
      SECRET_KEY: change-me
  db:
    image: postgres:17
  cache:
    image: redis:8
  proxy:
    image: traefik:v3.6
```

devient

```toml figala.toml
project = "my-app"

[services.web]
type = "web"
primary = true
dockerfile = "Dockerfile"
port = 8000

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
REDIS_URL = "redis://cache:6379/0"
SECRET_KEY = { generate = "secret" }
SITE_URL = "${{web.PUBLIC_URL}}"

[services.worker]
type = "worker"
dockerfile = "Dockerfile"
start = "celery -A app worker"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
REDIS_URL = "redis://cache:6379/0"
SECRET_KEY = "${{web.SECRET_KEY}}"

[services.cache]
type = "worker"
image = "docker.io/library/redis:8"
port = 6379
size = "256mb"

[databases.db]
engine = "postgres"
version = "17"
```

`STRIPE_API_KEY` figure dans `set_after`, et le proxy est indiqué comme omis dans les notes.

## Le déployer

```bash
figala deploy
figala env set STRIPE_API_KEY --service web --stdin
figala deploy --service worker
```

`figala deploy` applique `figala.toml` : la commande crée les services et la base de données, démarre les services qui s'exécutent à partir d'une
image, puis effectue le build du service principal. Chaque autre service dont le build se fait à partir du dossier se déploie avec `--service`. Une
variable prend effet au déploiement suivant.

Ce projet nécessite l'offre Pro : l'offre gratuite comprend un service web et un service cron par projet, et Pro permet
trois services à côté de la base de données.

## Ce qui n'est pas repris

- **Les données.** Chargez l'ancienne base de données Postgres comme indiqué dans [Migrer depuis une autre plateforme](/docs/migrate), ou avec `pg_restore`
  via `figala db connect`. Le contenu des volumes n'est pas copié.
- **Les fichiers individuels montés depuis l'hôte** (`./nginx.conf:/etc/nginx/nginx.conf`) : placez-les dans l'image avec `COPY`.
- **Le socket Docker, le réseau de l'hôte, les conteneurs privilégiés, les ports UDP.** Les applications s'exécutent isolées les unes des autres dans gVisor ;
  un conteneur qui gère d'autres conteneurs ne fonctionne pas.
- **`profiles`, `include` et `extends`** : les services associés à un profil sont omis, les fichiers inclus ne sont pas lus. Fusionnez-les
  d'abord avec `docker compose config`.
- **Plus d'un volume par service** : le premier est conservé, la note indique les autres.

Le fichier Compose peut faire au maximum 64 KiB, avec au maximum 30 services.
