---
description: Transformați un docker-compose.yml într-un figala.toml și implementați-l: containerele ca servicii, Postgres, MariaDB sau Redis ca bază de date administrată, parolele ca referințe și o listă cu ceea ce nu are echivalent.
nav: Implementare din Docker Compose
updated: 2026-12-23
source: docker-compose.md
source_hash: 0931256b62b25dd6
translation: machine
---
# Implementare (deployment) dintr-un fișier Docker Compose

Figala citește fișierul dumneavoastră `docker-compose.yml` și scrie fișierul [`figala.toml`](/docs/figala-toml) corespunzător. Verificați fișierul,
apoi îl implementați (deploy). Conversia nu creează nimic și nu necesită un cont.

```bash
curl --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app"
```

Răspunsul conține fișierul în `data.toml`, ce trebuie să știți despre el în `data.notes` și variabilele pe care trebuie să le setați
dumneavoastră în `data.set_after`. Pentru a scrie fișierul într-un singur pas:

```bash
curl -s --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app" | jq -r .data.toml > figala.toml
```

Cu CLI (0.3.0 sau mai nou), același lucru se face cu `figala init` în folderul fișierului Compose sau cu
`figala init --from docker-compose.prod.yml` pentru alt fișier. Un agent conectat la serverul MCP apelează
`validate_config` cu textul fișierului în `compose`.

## Ce devine fiecare element

| În Compose | Pe Figala |
|---|---|
| un serviciu cu `ports` | un serviciu public cu propria adresă HTTPS |
| un serviciu fără `ports` | un worker, accesibil numai în interiorul proiectului, sub propriul nume |
| `build` | același Dockerfile, cu build-ul făcut pe Figala |
| `image` | aceeași imagine; nota avertizează dacă tagul lipsește sau este `latest` |
| containerul `postgres`, `mariadb` sau `mysql` | [baza de date](/docs/databases) administrată a proiectului, cu backupuri |
| `redis` sau `valkey` alături de aceasta | un container în interiorul proiectului; baza de date administrată, dacă nu există alta |
| `DATABASE_URL`, `DB_HOST`, `DB_USER`, `DB_PASSWORD` și altele similare | referințe la baza de date administrată: `${{db.DATABASE_URL}}`, `${{db.PGHOST}}` |
| `SECRET_KEY`, `JWT_SECRET` și șiruri aleatorii similare | un secret generat, partajat de serviciile care îl partajau |
| alte parole și chei API | omise și enumerate: le setați cu `figala env set` |
| `http://localhost:8000` pentru un port publicat | adresa publică a serviciului respectiv: `${{web.PUBLIC_URL}}` |
| un volum cu nume sau un folder montat de pe gazdă | un volum; conținutul nu este copiat |
| un serviciu de migrare cu rulare unică, cu aceeași imagine | `predeploy`: rulează o singură dată înaintea fiecărei versiuni noi |
| Traefik, nginx-proxy, Certbot, Watchtower, pgAdmin, Mailpit | omise: platforma face această muncă |

Nicio parolă din fișierul Compose nu ajunge în `figala.toml` sau în răspuns.

## Un exemplu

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

devine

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

`STRIPE_API_KEY` se află în `set_after`, iar proxy-ul apare în note ca omis.

## Implementarea

```bash
figala deploy
figala env set STRIPE_API_KEY --service web --stdin
figala deploy --service worker
```

`figala deploy` aplică `figala.toml`: creează serviciile și baza de date, pornește serviciile care rulează dintr-o
imagine, apoi face build-ul serviciului principal. Orice alt serviciu al cărui build se face din folder se implementează cu `--service`. O
variabilă intră în vigoare la următoarea implementare.

Acest proiect necesită planul Pro: planul gratuit are un serviciu web și un serviciu cron per proiect, iar Pro are loc
pentru trei servicii pe lângă baza de date.

## Ce nu se preia

- **Datele.** Încărcați vechea bază de date Postgres ca în [Migrarea de pe altă platformă](/docs/migrate) sau cu `pg_restore`
  prin `figala db connect`. Conținutul volumelor nu este copiat.
- **Fișierele individuale montate de pe gazdă** (`./nginx.conf:/etc/nginx/nginx.conf`): puneți-le în imagine cu `COPY`.
- **Socketul Docker, rețeaua gazdei, containerele privilegiate, porturile UDP.** Aplicațiile rulează izolate unele de altele în gVisor;
  un container care gestionează alte containere nu funcționează.
- **`profiles`, `include` și `extends`**: serviciile din spatele unui profil sunt omise, fișierele incluse nu sunt citite. Îmbinați-le
  mai întâi cu `docker compose config`.
- **Mai mult de un volum per serviciu**: primul este păstrat, nota le numește pe celelalte.

Fișierul Compose poate avea cel mult 64 KiB, cu cel mult 30 de servicii.
