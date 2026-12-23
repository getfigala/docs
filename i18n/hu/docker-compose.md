---
description: Készíts a docker-compose.yml fájlból figala.toml fájlt, és telepítsd: a konténerekből szolgáltatások lesznek, a Postgres, a MariaDB vagy a Redis lesz a felügyelt adatbázis, a jelszavakból hivatkozások lesznek, és listát kapsz arról, aminek nincs megfelelője.
nav: Telepítés Docker Compose-ból
updated: 2026-12-23
source: docker-compose.md
source_hash: 0931256b62b25dd6
translation: machine
---
# Telepítés Docker Compose-fájlból

A Figala beolvassa a `docker-compose.yml` fájlodat, és megírja a hozzá tartozó [`figala.toml`](/docs/figala-toml) fájlt. Ellenőrzöd a fájlt,
majd telepíted. Az átalakítás semmit sem hoz létre, és nem kell hozzá fiók.

```bash
curl --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app"
```

A válaszban a `data.toml` tartalmazza a fájlt, a `data.notes` a hozzá tartozó tudnivalókat, a `data.set_after` pedig azokat a változókat, amelyeket
neked kell beállítanod. Így írhatod ki a fájlt egy lépésben:

```bash
curl -s --data-binary @docker-compose.yml "https://figala.dev/v1/compose?project=my-app" | jq -r .data.toml > figala.toml
```

A CLI-vel (0.3.0 vagy újabb) ugyanez a `figala init` a Compose-fájl mappájában, más fájl esetén pedig a
`figala init --from docker-compose.prod.yml`. Az MCP-szerverhez bekötött ügynök a
`validate_config` eszközt hívja meg, és a fájl szövegét a `compose` mezőben adja át.

## Miből mi lesz

| A Compose-ban | A Figalán |
|---|---|
| szolgáltatás `ports` beállítással | nyilvános szolgáltatás saját HTTPS-címmel |
| szolgáltatás `ports` nélkül | háttérfolyamat (worker), amely csak a projekten belül, a saját nevén érhető el |
| `build` | ugyanaz a Dockerfile, a Figalán buildelve |
| `image` | ugyanaz az image; a megjegyzés figyelmeztet, ha a címke hiányzik vagy `latest` |
| a `postgres`, `mariadb` vagy `mysql` konténer | a projekt felügyelt [adatbázisa](/docs/databases), biztonsági mentésekkel |
| mellette `redis` vagy `valkey` | konténer a projekten belül; ha nincs másik adatbázis, akkor ez lesz a felügyelt adatbázis |
| `DATABASE_URL`, `DB_HOST`, `DB_USER`, `DB_PASSWORD` és hasonlók | hivatkozások a felügyelt adatbázisra: `${{db.DATABASE_URL}}`, `${{db.PGHOST}}` |
| `SECRET_KEY`, `JWT_SECRET` és hasonló véletlenszerű karakterláncok | generált titok, amelyen ugyanazok a szolgáltatások osztoznak, mint korábban |
| egyéb jelszavak és API-kulcsok | kimaradnak, és listába kerülnek: a `figala env set` paranccsal állítod be őket |
| `http://localhost:8000` egy közzétett portnál | az adott szolgáltatás nyilvános címe: `${{web.PUBLIC_URL}}` |
| elnevezett kötet vagy a gazdagépről csatolt mappa | kötet; a tartalma nem másolódik át |
| egyszer lefutó migrációs szolgáltatás ugyanazzal az image-dzsel | `predeploy`: minden új verzió előtt egyszer lefut |
| Traefik, nginx-proxy, Certbot, Watchtower, pgAdmin, Mailpit | kimarad: ezt a munkát a platform végzi |

A Compose-fájlból egyetlen jelszó sem kerül be a `figala.toml` fájlba vagy a válaszba.

## Egy példa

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

ebből ez lesz:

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

A `STRIPE_API_KEY` a `set_after` listában van, a proxy pedig kihagyottként szerepel a megjegyzések között.

## Telepítés

```bash
figala deploy
figala env set STRIPE_API_KEY --service web --stdin
figala deploy --service worker
```

A `figala deploy` alkalmazza a `figala.toml` fájlt: létrehozza a szolgáltatásokat és az adatbázist, elindítja az image-ből futó
szolgáltatásokat, majd buildeli a fő szolgáltatást. A mappából buildelt összes többi szolgáltatást a `--service` kapcsolóval telepíted. A
változók a következő telepítéssel lépnek érvénybe.

Ehhez a projekthez a Pro csomag kell: az ingyenes csomagban projektenként egy webszolgáltatás és egy cron szolgáltatás van, a Pro csomagban pedig
három szolgáltatás fér el az adatbázis mellett.

## Ami nem kerül át

- **Az adatok.** A régi Postgres-adatbázist a [Költözés másik platformról](/docs/migrate) oldalon leírt módon töltsd be, vagy a `pg_restore`
  paranccsal a `figala db connect` kapcsolatán keresztül. A kötetek tartalma nem másolódik át.
- **A gazdagépről csatolt egyes fájlok** (`./nginx.conf:/etc/nginx/nginx.conf`): tedd be őket az image-be a `COPY` utasítással.
- **A Docker-socket, a gazdagép hálózatának használata, a privilegizált konténerek, az UDP-portok.** Az alkalmazások egymástól elkülönítve, gVisorban futnak;
  más konténereket kezelő konténer nem működik.
- **`profiles`, `include` és `extends`**: a profilhoz kötött szolgáltatások kimaradnak, a beemelt fájlokat a Figala nem olvassa be. Előbb
  fésüld össze őket a `docker compose config` paranccsal.
- **Szolgáltatásonként egynél több kötet**: az első marad meg, a többit a megjegyzés sorolja fel.

A Compose-fájl legfeljebb 64 KiB méretű lehet, és legfeljebb 30 szolgáltatást tartalmazhat.
