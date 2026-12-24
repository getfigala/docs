---
description: Mutați aplicații de pe un server Coolify găzduit de dumneavoastră pe Figala: resursele ca servicii, Docker Compose, variabilele de mediu, baza de date Postgres, sarcinile programate, domeniul și când să rămâneți la Coolify.
nav: De la Coolify
updated: 2026-12-24
source: migrate/coolify.md
source_hash: 8cd81caf72d0a3d0
translation: machine
---
# Migrarea de la Coolify

Coolify rulează aplicațiile dumneavoastră pe un server pe care îl întrețineți. Trecerea la Figala înseamnă că serverul, actualizările, backupurile și monitorizarea lui nu mai sunt
în sarcina dumneavoastră. Aplicațiile în sine se schimbă puțin: Figala construiește același Dockerfile, același fișier Compose și aceleași proiecte Railpack.

Aplicația veche continuă să vă deservească utilizatorii până la ultimul pas, așa că vă puteți opri în orice moment. Această pagină este scrisă de Figala; ceea ce
spune despre Coolify a fost citit în documentația proprie a Coolify la 24 decembrie 2026 ([surse](#sources)).

## 1. Scrieți figala.toml

| Pe Coolify | Pe Figala |
|---|---|
| o aplicație din Git, construită cu Nixpacks sau Railpack | un serviciu; Railpack o detectează, de cele mai multe ori fără configurare |
| o aplicație cu un Dockerfile | același `Dockerfile` |
| o resursă Docker Compose | `figala init --from docker-compose.yml` scrie `figala.toml` ([Docker Compose](../docker-compose.md)) |
| o imagine gata făcută | `type = "image"` cu un tag exact |
| Ports Exposes | `port`, sau ascultați pe `PORT` |
| Comanda pre-deployment | `predeploy`: rulează în imaginea nouă înainte de comutare; Coolify o rulează în containerul vechi |
| Comanda post-deployment | un [job unic](../cli.md#figala-job) |
| Scheduled Tasks | un serviciu cu `type = "cron"`, `schedule` și `command`; programarea Figala este în UTC, cea a Coolify urmează fusul orar al serverului |
| Stocare persistentă | `volume = { path = "/data", size = "1gb" }`, sau [stocare de fișiere](../storage.md) |
| o resursă Postgres | `[databases.db]` cu `engine = "postgres"` |
| un serviciu instalat dintr-un clic (n8n, Umami, …) | unul dintre [șabloane](https://figala.dev/templates), sau imaginea lui |

Un exemplu complet:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.cleanup]
type = "cron"
schedule = "30 2 * * *"
command = "node cleanup.js"

[services.cleanup.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Apoi `npx figala deploy`. Un proiect Figala este o aplicație cu serviciile ei și o bază de date; creați câte un proiect pentru fiecare aplicație de pe server.

## 2. Mutați variabilele

Pe pagina **Environment Variables** a resursei, comutați la vizualizarea Developer: aceasta afișează toate valorile în format `.env`. Copiați-le într-un
fișier `.env`. O valoare blocată nu poate fi citită din nou: obțineți-o de acolo de unde provine sau creați una nouă. Eliminați adresa bazei de date, care
pe Figala provine de la baza de date proprie a proiectului. Apoi:

```bash
figala env push .env
```

Fiecare valoare este stocată ca secret; cu un agent, se folosește `set_env`. Codul care citește `COOLIFY_URL`, `COOLIFY_FQDN` sau o variabilă `SERVICE_FQDN_…` are nevoie de o valoare stabilită de dumneavoastră. Ștergeți fișierul `.env` când ați terminat.

## 3. Copiați baza de date Postgres

Serverul este al dumneavoastră, așa că nu trebuie deschis nimic. Prin SSH, cu numele containerului bazei de date:

```bash
ssh root@<server> "docker exec <container> pg_dump -U postgres --no-owner --no-acl <database>" > dump.sql
figala db shell -- -f dump.sql
```

`figala db shell` rulează `psql` de pe calculatorul dumneavoastră pe baza de date Figala, printr-un tunel; nu trebuie deschis nimic către
internet.

Comparați apoi numărul de rânduri din cele mai importante tabele: `figala db query "select count(*) from users"`. Un fișier de backup
creat de Coolify este în formatul custom al `pg_dump`; `pg_restore --no-owner --no-acl -f dump.sql <file>` îl transformă în SQL.

Copia este un instantaneu: rândurile scrise în baza de date veche după realizarea ei nu sunt transferate. Puneți aplicația veche în modul doar citire sau în modul de mentenanță
pentru copia finală, sau copiați o dată pentru testare și încă o dată chiar înainte de comutare, într-o bază de date nouă. Dacă baza de date veche folosește extensii
(`pgvector`, `postgis`), enumerați-le mai întâi în `figala.toml` ([Baze de date](../databases.md#postgres-only)).

## 4. Verificați, apoi comutați domeniul

Aplicația rulează mai întâi la `<project>.figala.app`. Când totul funcționează acolo:

```bash
figala domains add www.example.com --migration
```

`--migration` pregătește certificatul înainte ca traficul să fie mutat ([mutarea unui domeniu online](../domains.md#moving-a-live-domain-without-downtime)). La furnizorul dumneavoastră de DNS, eliminați înregistrarea `A` care indică spre serverul dumneavoastră și setați înregistrarea `CNAME` pe care o afișează Figala. Pentru domeniul rădăcină, consultați
[domeniul rădăcină (apex)](../domains.md#the-apex-domain-examplecom).

Păstrați aplicația veche câteva zile. Pentru a reveni, îndreptați din nou înregistrarea spre adresa veche.

## Când să rămâneți la Coolify

- **Multe aplicații mici pe un singur server:** serverul costă la fel indiferent câte aplicații rulează. Pentru o agenție cu zece site-uri mici, Coolify este
  mai ieftin; [Figala vs Coolify](https://figala.dev/compare/coolify) prezintă cifrele.
- **Aveți nevoie de root**, de porturi TCP sau UDP brute, de un GPU sau de software care necesită o mașină întreagă.
- **Vă place să administrați servere**, iar cineva preia sarcina când sunteți în concediu.

Ce face Figala în locul dumneavoastră: actualizări ale sistemului și ale bazei de date, backupuri cu test de restaurare, certificate, monitorizare, izolare
între aplicații cu gVisor și livrarea e-mailurilor. Pro costă €12 pe lună, fără TVA, per proiect.

## Cu un agent AI

Lipiți acest text în Claude Code, Codex, Cursor sau alt agent, în repository-ul aplicației:

<!-- prompt -->

> Mută această aplicație de pe Coolify pe Figala. Citește mai întâi https://figala.dev/agents.md și https://figala.dev/docs/migrate/coolify.md. Scrie
> figala.toml, implementează aplicația (deploy) și anunță-mă înainte de a copia baza de date sau de a modifica DNS-ul.

<!-- /prompt -->

## Surse

Citite la 24 decembrie 2026:

- [Variabile de mediu](https://coolify.io/docs/applications/configuration/environment-variables)
- [Configurare generală: build packs, pre-deployment și post-deployment](https://coolify.io/docs/applications/configuration/general)
- [PostgreSQL](https://coolify.io/docs/databases/postgresql)
- [Backupuri](https://coolify.io/docs/databases/backups)
- [Sarcini programate](https://coolify.io/docs/core/automation/scheduled-tasks/create-a-task)
- [Domenii](https://coolify.io/docs/core/networking/domains)
