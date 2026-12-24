---
description: Mutați o aplicație Fly.io pe Figala: fly.toml ca figala.toml, secrete, Managed Postgres prin fly mpg proxy, volume, joburi programate, domeniul și ce este diferit.
nav: De la Fly.io
updated: 2026-12-24
source: migrate/fly-io.md
source_hash: 7ed06b9f3a02ebf3
translation: machine
---
# Migrarea de la Fly.io

O aplicație Fly.io constă de obicei dintr-un Dockerfile și un `fly.toml`. Figala face build din același Dockerfile; `fly.toml` devine `figala.toml`, iar
baza de date se mută prin proxy-ul propriu al Fly.

Aplicația veche continuă să vă deservească utilizatorii până la ultimul pas, așa că vă puteți opri în orice moment. Această pagină este scrisă de Figala; ceea ce
afirmă despre Fly.io a fost citit în documentația proprie a Fly.io la 24 decembrie 2026 ([surse](#sources)).

## 1. Transformați fly.toml în figala.toml

Dacă fișierul nu se află în repository, `fly config save -a <app>` îl scrie.

| În `fly.toml` | În `figala.toml` |
|---|---|
| `[build] dockerfile` | `dockerfile`; un fișier numit `Dockerfile` din rădăcină este găsit și fără această opțiune |
| `[http_service] internal_port` | `port`, sau omiteți-l și ascultați pe `PORT` |
| `[[http_service.checks]] path` | `health` |
| `[deploy] release_command` | `predeploy` |
| `[processes]` | câte un serviciu pentru fiecare: procesul web cu `primary = true`, celelalte cu `type = "worker"` (planul Pro și cele superioare) |
| `[env]` | `[services.<name>.env]` |
| `[mounts]` | `volume = { path = "/data", size = "1gb" }` |
| Cron Manager, Supercronic, Machines programate | un serviciu cu `type = "cron"`, `schedule` (UTC) și `command` |
| Managed Postgres | `[databases.db]` cu `engine = "postgres"` |
| `<app>.internal` | numele serviciului ca nume de gazdă, în interiorul proiectului |
| `primary_region`, `fly scale count` în mai multe regiuni | nu este disponibil: o singură regiune, `replicas` pentru mai multe instanțe |

Un exemplu complet:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
port = 8080
predeploy = "/app/bin/migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Apoi `npx figala deploy`.

## 2. Mutați variabilele

Fly afișează numele unui secret, niciodată valoarea acestuia. Aplicația dumneavoastră care rulează le are în mediul său:

```bash
fly ssh console -a <app> -C printenv > .env
```

Păstrați în fișier numai variabilele dumneavoastră: ștergeți `FLY_*`, `PATH`, `HOME` și altele asemenea, precum și `DATABASE_URL`, care pe Figala provine din baza de date
proprie a proiectului. Apoi:

```bash
figala env push .env
```

Fiecare valoare este stocată ca secret; cu un agent, comanda este `set_env`. Codul care citește `FLY_REGION`, `FLY_APP_NAME` sau `PRIMARY_REGION` are nevoie de o valoare stabilită de dumneavoastră sau linia poate fi eliminată. Ștergeți fișierul `.env` când ați terminat.

## 3. Copiați baza de date Postgres

Managed Postgres de la Fly nu este accesibil din internet, așa că efectuați copierea de pe propriul calculator. Într-un terminal:

```bash
fly mpg proxy <cluster id>
```

Acesta ascultă pe `localhost:16380`. În altul, cu utilizatorul, parola și numele bazei de date ale clusterului:

```bash
pg_dump --no-owner --no-acl -f dump.sql "postgres://user:password@localhost:16380/db"
figala db shell -- -f dump.sql
```

`figala db shell` rulează `psql` de pe calculatorul dumneavoastră asupra bazei de date Figala printr-un tunel; nimic nu trebuie deschis către
internet.

Pentru varianta mai veche, Fly Postgres fără administrare, comanda este `fly proxy 5432 -a <database app>`.

Comparați după aceea numărul de rânduri din cele mai importante tabele: `figala db query "select count(*) from users"`.

Copia este un instantaneu: rândurile scrise în baza de date veche după realizarea ei nu sunt transferate. Puneți aplicația veche în modul doar citire sau în modul de mentenanță
pentru copia finală sau copiați o dată pentru testare și încă o dată chiar înainte de comutare, într-o bază de date nouă. Dacă baza de date veche folosește extensii
(`pgvector`, `postgis`), enumerați-le mai întâi în `figala.toml` ([Baze de date](../databases.md#postgres-only)).

## 4. Verificați, apoi comutați domeniul

Aplicația rulează mai întâi la `<project>.figala.app`. Când totul funcționează acolo:

```bash
figala domains add www.example.com --migration
```

`--migration` pregătește certificatul înainte ca traficul să fie mutat ([mutarea unui domeniu online](../domains.md#moving-a-live-domain-without-downtime)). La furnizorul dumneavoastră DNS, eliminați înregistrările `A` și `AAAA` ale Fly pentru numele respectiv și setați înregistrarea `CNAME` pe care o afișează Figala. Pentru domeniul rădăcină, consultați
[domeniul rădăcină (apex)](../domains.md#the-apex-domain-examplecom).

Păstrați aplicația veche câteva zile. Pentru a reveni, îndreptați din nou înregistrarea către adresa veche.

## Ce este diferit

- **O singură regiune.** Dacă aplicația dumneavoastră rulează aproape de utilizatori de pe mai multe continente, acesta este punctul forte al Fly, iar Figala nu îl înlocuiește. Figala
  rulează în Nürnberg, Germania, în spatele rețelei edge Cloudflare.
- **Un preț fix în loc de plata în funcție de utilizare.** Pro costă €12 pe lună fără TVA per proiect, cu baza de date inclusă.
  [Figala vs Fly.io](https://figala.dev/compare/fly) calculează trei scenarii de utilizare linie cu linie, inclusiv acolo unde Fly.io este mai ieftin.
- **Fără mașină virtuală:** aplicațiile rulează ca containere sub gVisor. Nu există acces `ssh` în aplicație; [joburile unice](../cli.md#figala-job) rulează o comandă
  cu imaginea și variabilele versiunii online.
- **Numai HTTP, WebSocket și SSE** intră din internet: un serviciu TCP sau UDP brut nu poate fi mutat.
- **Baza de date** are restaurare la un moment dat în planul Pro: orice secundă din ultimele 14 zile.

## Cu un agent AI

Lipiți acest text în Claude Code, Codex, Cursor sau în alt agent, în repository-ul aplicației:

<!-- prompt -->

> Mută această aplicație de la Fly.io la Figala. Citește mai întâi https://figala.dev/agents.md și https://figala.dev/docs/migrate/fly-io.md. Scrie
> figala.toml, implementează aplicația (deploy) și anunță-mă înainte de a copia baza de date sau de a modifica DNS.

<!-- /prompt -->

## Surse

Citite la 24 decembrie 2026:

- [Referința fly.toml](https://docs.fly.io/reference/configuration)
- [Secrete](https://docs.fly.io/apps/secrets)
- [fly ssh console](https://docs.fly.io/flyctl/ssh-console)
- [Managed Postgres: creare și conectare](https://docs.fly.io/postgres/create-and-connect)
- [Programarea sarcinilor](https://docs.fly.io/blueprints/task-scheduling)
- [Domenii proprii](https://docs.fly.io/networking/custom-domain)
