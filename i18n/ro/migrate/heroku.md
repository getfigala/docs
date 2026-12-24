---
description: Mutați o aplicație Heroku pe Figala pas cu pas: Procfile ca figala.toml, variabilele de configurare, Heroku Postgres cu verificarea numărului de rânduri, joburile Scheduler, domeniul și ce este diferit.
nav: De la Heroku
updated: 2026-12-24
source: migrate/heroku.md
source_hash: 845b51d1f7769468
translation: machine
---
# Migrarea de la Heroku

O aplicație Heroku se mută pe Figala așa cum este: același cod, pornit cu aceleași comenzi. Fișierul `Procfile` devine `figala.toml`,
variabilele de configurare se mută cu două comenzi, iar Figala copiază baza de date Postgres.

Aplicația veche continuă să vă servească utilizatorii până la ultimul pas, așa că vă puteți opri în orice moment. Această pagină este scrisă de Figala; ceea ce
spune despre Heroku a fost citit în documentația proprie a Heroku pe 24 decembrie 2026 ([surse](#sources)).

## 1. Transformați Procfile în figala.toml

| Pe Heroku | Pe Figala |
|---|---|
| `web:` în `Procfile` | un serviciu cu `primary = true` și `start` |
| `worker:` și alte tipuri de procese | un serviciu cu `type = "worker"` (de la planul Pro în sus) |
| `release:` | `predeploy` la serviciul web: rulează o singură dată înainte de comutare, iar dacă eșuează, rămâne versiunea veche |
| Heroku Scheduler | un serviciu cu `type = "cron"`, `schedule` (UTC) și `command` |
| Heroku Postgres | `[databases.db]` cu `engine = "postgres"` |
| Heroku Key-Value Store | `engine = "valkey"` dacă este singura bază de date sau un container Valkey lângă Postgres |
| Buildpacks | detectate de [Railpack](https://railpack.com) din fișierul lockfile sau `Dockerfile`-ul dumneavoastră |
| `heroku-postbuild` în `package.json` | mutați comanda în scriptul `build` |
| Dimensiunea dyno-ului | `size` al serviciului; memoria planului este partajată de serviciile proiectului |

Acest `Procfile`:

```text
web: gunicorn config.wsgi
worker: python manage.py process_tasks
release: python manage.py migrate
```

devine acest `figala.toml` în rădăcina repository-ului:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT"
predeploy = "python manage.py migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "python manage.py process_tasks"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.nightly]
type = "cron"
schedule = "0 3 * * *"
command = "python manage.py clearsessions"

[services.nightly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Apoi `npx figala deploy`. Ca pe Heroku, aplicația ascultă pe `PORT`; legați-o la `0.0.0.0`.

## 2. Mutați variabilele

```bash
heroku config -a <app> -s > .env
```

Eliminați din fișier `DATABASE_URL`, `REDIS_URL` și adresele celorlalte suplimente: pe Figala, acestea provin din resursele proprii
ale proiectului. Apoi:

```bash
figala env push .env
```

Fiecare valoare este stocată ca secret; cu un agent, este `set_env`. Codul care citește `HEROKU_APP_NAME`, `HEROKU_RELEASE_VERSION` sau `DYNO` are nevoie de o valoare proprie, stabilită de dumneavoastră. Ștergeți fișierul `.env` când ați terminat.

## 3. Copiați baza de date Postgres

Heroku Postgres acceptă conexiuni din exterior cu SSL, cu excepția Private Spaces și a planurilor Shield. Obțineți adresa:

```bash
heroku pg:credentials:url DATABASE -a <app>
```

Figala copiază baza de date pentru dumneavoastră și compară numărul de rânduri din fiecare tabel în ambele părți. În panou, este pagina
**Migrare**; cu API-ul:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

`<id>` este cel al raportului de compatibilitate ([cum porniți unul](../migrate.md#the-compatibility-report)). Șirul de conexiune este
stocat criptat și șters când se încheie copierea.

Manual sau dintr-un Private Space:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the address>"
figala db shell -- -f dump.sql
```

`figala db shell` rulează `psql` de pe computerul dumneavoastră pe baza de date Figala printr-un tunel; nimic nu trebuie deschis către
internet.

Copia este un instantaneu: rândurile scrise ulterior în baza de date veche nu sunt preluate. Puneți aplicația veche în modul doar citire sau în modul de mentenanță
pentru copierea finală ori copiați o dată pentru testare și din nou chiar înainte de comutare, într-o bază de date nouă. Dacă baza de date veche folosește extensii
(`pgvector`, `postgis`), enumerați-le mai întâi în `figala.toml` ([Baze de date](../databases.md#postgres-only)).

## 4. Verificați, apoi comutați domeniul

Aplicația rulează mai întâi la `<project>.figala.app`. Când totul funcționează acolo:

```bash
figala domains add www.example.com --migration
```

`--migration` pregătește certificatul înainte ca traficul să se mute ([mutarea unui domeniu online](../domains.md#moving-a-live-domain-without-downtime)). La furnizorul dumneavoastră de DNS, înlocuiți `CNAME`-ul către `….herokudns.com` cu cel afișat de Figala. Heroku are nevoie de un `ALIAS` sau `ANAME` pentru un domeniu
rădăcină; ce îi trebuie platformei Figala găsiți la [domeniul rădăcină (apex)](../domains.md#the-apex-domain-examplecom).

Păstrați aplicația veche câteva zile. Pentru a reveni, îndreptați din nou înregistrarea către adresa veche.

## Ce este diferit

- **Prețul este fix per proiect.** Pro costă €12 pe lună fără TVA pentru până la 3 servicii în 1 GB de memorie, cu baza de date
  inclusă. [Figala vs. Heroku](https://figala.dev/compare/heroku) calculează trei scenarii de utilizare rând cu rând, inclusiv acolo unde Heroku este mai ieftin.
- **Planul gratuit** rulează un serviciu web, un job cron și o bază de date Postgres fără card; aplicația intră în repaus după 15 minute
  fără cereri.
- **Discul:** sistemul de fișiere al unui dyno este șters la fiecare repornire. Pe Figala, un serviciu poate avea un `volume` persistent și există
  [stocare de fișiere](../storage.md) pentru încărcări.
- **E-mailul** face parte din platformă: [e-mailul aplicației](../email.md) înlocuiește un supliment de e-mail pentru mesajele tranzacționale.
- **O singură regiune**, Nürnberg, în Germania. Pe Heroku alegeți între Statele Unite și Europa.
- **Nu există un marketplace de suplimente.** Un serviciu pe care îl folosiți printr-un supliment funcționează în continuare cu adresa și cheia proprii.
- Heroku a anunțat în 2026 că noile contracte Enterprise Account sunt disponibile numai în cazuri limitate; pentru clienții care plătesc cu
  cardul nu a anunțat nicio modificare de preț.

## Două luni de credit

Cu ultima dumneavoastră factură Heroku primiți drept credit două luni de taxe Figala, o singură dată per organizație: [cum o
trimiteți](../migrate.md#migration-credit).

## Cu un agent AI

Lipiți acest text în Claude Code, Codex, Cursor sau alt agent, în repository-ul aplicației:

<!-- prompt -->

> Mută această aplicație de pe Heroku pe Figala. Citește mai întâi https://figala.dev/agents.md și https://figala.dev/docs/migrate/heroku.md. Scrie
> figala.toml, implementează aplicația (deploy) și anunță-mă înainte să copiezi baza de date sau să modifici DNS-ul.

<!-- /prompt -->

## Surse

Citite pe 24 decembrie 2026:

- [Comenzile Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli-commands)
- [Conectarea la Heroku Postgres](https://devcenter.heroku.com/articles/connecting-heroku-postgres)
- [Importul și exportul bazelor de date Heroku Postgres](https://devcenter.heroku.com/articles/heroku-postgres-import-export)
- [Procfile](https://devcenter.heroku.com/articles/procfile)
- [Faza de release](https://devcenter.heroku.com/articles/release-phase)
- [Heroku Scheduler](https://devcenter.heroku.com/articles/scheduler)
- [Dyno-uri: sistemul de fișiere efemer](https://devcenter.heroku.com/articles/dynos)
- [Nume de domenii proprii](https://devcenter.heroku.com/articles/custom-domains)
- [O actualizare despre Heroku](https://www.heroku.com/blog/an-update-on-heroku/)
