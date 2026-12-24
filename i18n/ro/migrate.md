---
description: Mutați o aplicație pe Figala de pe Heroku, Render, Railway, Fly.io, Vercel, Netlify, Coolify, Koyeb, Deno Deploy, Val Town, Lovable sau Bolt: un ghid pentru fiecare platformă, raportul de compatibilitate, variabilele, baza de date Postgres cu verificarea numărului de rânduri și schimbarea domeniului.
nav: Migrare de pe altă platformă
updated: 2026-12-24
source: migrate.md
source_hash: 49522703b8ce2ee0
translation: machine
---
# Migrare de pe altă platformă

O migrare are șase pași. Platforma veche continuă să vă servească utilizatorii până la ultimul:

1. Alegeți platforma sursă și repository-ul.
2. Citiți **raportul de compatibilitate**: ce anume din cod este legat de platforma veche, cu înlocuitorul de pe Figala.
3. Lipiți variabilele.
4. Copiați baza de date Postgres. Figala compară numărul de rânduri al fiecărui tabel.
5. Verificați aplicația la adresa ei Figala.
6. Schimbați domeniul, numai după ce aprobați acest lucru.

În panoul de control, aceasta este pagina **Migrare** a organizației dumneavoastră (Primii pași → Prin migrare). Tot ce urmează
funcționează și cu [API](/docs/api), deci un agent poate face același lucru.

## Un ghid pentru fiecare platformă

Fiecare ghid pune în corespondență configurația platformei vechi cu `figala.toml`, linie cu linie, arată cum se extrag variabilele și baza de date
și enumeră ce este diferit sau ce lipsește pe Figala:

| De pe | Ce se mută |
|---|---|
| [Heroku](migrate/heroku.md) | `Procfile`, variabilele de configurare (config vars), Heroku Postgres, Heroku Scheduler |
| [Render](migrate/render.md) | `render.yaml`, variabilele de mediu, Render Postgres, joburile cron, discurile |
| [Railway](migrate/railway.md) | `railway.json` sau `railway.toml`, variabilele, Postgres, volumele, programările cron |
| [Fly.io](migrate/fly-io.md) | `fly.toml`, secretele, Managed Postgres, volumele, joburile programate |
| [Vercel](migrate/vercel.md) | funcțiile, `vercel.json`, joburile cron, variabilele de mediu, o bază de date din Marketplace |
| [Netlify](migrate/netlify.md) | `netlify.toml`, funcțiile, formularele, funcțiile programate, variabilele de mediu |
| [Coolify](migrate/coolify.md) | aplicațiile, resursele Docker Compose, bazele de date, sarcinile programate |
| [Koyeb](migrate/koyeb.md) | serviciile, variabilele de mediu, un Database Service |
| [Deno Deploy](migrate/deno-deploy.md) | aplicațiile `Deno.serve`, Deno KV, `Deno.cron`, o bază de date Prisma Postgres |
| [Val Town](migrate/val-town.md) | val-urile HTTP și cron, `std/sqlite`, `std/blob` |
| Lovable sau Bolt | [Găzduiți o aplicație Lovable](choose/lovable-app-hosting.md) |
| un fișier Docker Compose de pe orice server | [Implementați (deploy) dintr-un fișier Docker Compose](/docs/docker-compose) |

De pe o platformă care nu este în listă funcționează aceleași trei comenzi: `npx figala deploy` în folder, `figala env push .env` pentru
variabile și `figala db shell -- -f dump.sql` pentru un dump Postgres.

## Raportul de compatibilitate

Figala citește repository-ul și enumeră ce nu va funcționa la fel în afara platformei vechi. Fiecare constatare conține
tiparul, fișierele și înlocuitorul:

| Constatare | Înlocuitor pe Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Pachetul `pg` cu `DATABASE_URL`, o bază de date Valkey cu `REDIS_URL`, stocare de fișiere cu orice client S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Măsoară numai pe Vercel: eliminați-le sau implementați (deploy) șablonul Umami |
| `export const runtime = 'edge'` | Ștergeți linia: Figala rulează Node, ruta funcționează la fel |
| redirecționările, rescrierile și anteturile din `vercel.json` | Cele proprii framework-ului (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| joburile cron din `vercel.json` | Un serviciu cron în `figala.toml` |
| funcțiile din `api/` (Vercel, fără Next.js), `netlify/functions/` | Rute ale aplicației sau un serviciu separat |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; formularul este prelucrat de aplicație, mesajul este trimis prin [e-mailul aplicației](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Servicii și baze de date în [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Este convertit în `figala.toml` pentru dumneavoastră: [Implementați (deploy) dintr-un fișier Docker Compose](/docs/docker-compose) |
| `process.env.VERCEL_URL` și alte variabile ale platformei | O variabilă proprie sau adresa serviciului |

Porniți un raport dintr-un repository aflat în instalarea GitHub a organizației dumneavoastră (Figala doar îl citește):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Sau trimiteți fișierele în sine (`files`: cale → conținut, cel mult 300 de fișiere și 2 MB), de exemplu dintr-un folder local
care nu este pe GitHub. Recitiți raportul oricând cu `GET /v1/imports/{id}/report`; constatările sunt în
`findings`, fiecare cu `id`, `rule`, `severity` (`warning` sau `info`), `pattern`, `files` și `replacement` (în engleză;
panoul de control îl afișează în limba dumneavoastră).

## Variabile

Lipiți fișierul `.env` al platformei vechi într-un serviciu cu `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Fiecare valoare este stocată ca secret. Variabilele proprii ale platformei vechi
sunt omise: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` și
`FIGALA_*`. Răspunsul enumeră cheile, niciodată valorile. Următoarea implementare (deployment) pornește cu ele.

## Baza de date

Figala copiază o bază de date Postgres într-o bază de date Postgres a proiectului cu `pg_dump` și `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- Baza de date țintă trebuie să fie pregătită. Tabelele ei cu aceleași nume sunt înlocuite, deci copiați într-o bază de date nouă.
- Schema, datele, secvențele, indecșii, vizualizările și constrângerile sunt preluate. Proprietarii și drepturile acordate (grants) nu sunt preluate:
  totul aparține utilizatorului propriu al bazei de date.
- Dacă sursa folosește extensii, activați-le mai întâi în baza de date țintă ([Baze de date](/docs/databases)).
- Baza de date veche trebuie să accepte conexiuni din internet cu parolă (majoritatea furnizorilor au un șir de conexiune
  pentru aceasta).
- Importul rulează în fundal. `GET /v1/imports/{id}` arată `database.status`: `queued`, `running`, apoi `done`
  cu numărul de tabele și de rânduri din ambele părți sau `failed` cu eroarea. Un tabel al cărui număr de rânduri diferă este
  menționat în listă, iar importul este considerat eșuat.
- Șirul de conexiune este stocat criptat și este șters când se încheie importul.

Dacă baza de date veche nu este accesibilă din internet, faceți un dump dintr-un loc de unde este accesibilă
(`pg_dump --no-owner --no-acl -f dump.sql …`) și încărcați-l printr-un tunel: `figala db shell -- -f dump.sql`.

MariaDB, Valkey și alte baze de date nu se copiază în acest mod: exportați de la furnizorul vechi și importați cu
instrumentele proprii ale bazei de date.

## Mai întâi adresa figala.app, apoi domeniul

Aplicația rulează la adresa ei Figala (`<service>--<project>.figala.app`) în timp ce platforma veche continuă să servească domeniul.
Când totul funcționează acolo, adăugați domeniul la serviciu și modificați înregistrările așa cum descrie
[Domenii proprii](/docs/domains). Până atunci, nu se mută nimic.

## Platforme care se închid

- **Val Town** încetează să ruleze val-uri la 10 ianuarie 2027. Un val se mută pe Figala ca o mică aplicație Deno sau Node, iar handlerul său rămâne așa cum este:
  [Migrare de pe Val Town](migrate/val-town.md).
- **Deno Deploy** se închide în aprilie 2027. Aplicația păstrează `Deno.serve`; Deno KV se mută în Postgres cu un script:
  [Migrare de pe Deno Deploy](migrate/deno-deploy.md).

## Credit pentru migrare

Încărcați ultima factură a furnizorului vechi (PDF, cel mult 5 MB) cu `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rolul de proprietar sau de facturare). După ce un administrator Figala o aprobă, primiți taxele pe două luni sub formă de
credit: la un plan lunar, o reducere de 100% timp de două luni, la un plan anual, taxele pe două luni în sold. Se acordă o singură dată pentru fiecare
organizație.

## Cu un agent

Dați agentului dumneavoastră raportul și această pagină, de exemplu: „Citește figala.dev/docs/migrate și fă modificările din raportul de compatibilitate
Figala în acest repository; raportul este `GET /v1/imports/<id>/report`.” Panoul de control are această propoziție
gata de copiat. Schimbarea domeniului rămâne în sarcina dumneavoastră.
