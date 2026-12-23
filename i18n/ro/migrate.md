---
description: Mutați o aplicație pe Figala de pe Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable, Bolt sau Val Town: raportul de compatibilitate cu înlocuitorul pentru fiecare constatare, variabilele, baza de date Postgres cu verificarea numărului de rânduri, adresa figala.app și schimbarea domeniului.
nav: Migrarea de pe altă platformă
updated: 2026-12-23
source: migrate.md
source_hash: 1c3519169a3d260d
translation: machine
---
# Migrarea de pe altă platformă

O migrare are șase pași. Vechea platformă continuă să vă deservească utilizatorii până la ultimul:

1. Alegeți platforma sursă și repository-ul.
2. Citiți **raportul de compatibilitate**: ce anume din cod este legat de vechea platformă, cu înlocuitorul de pe Figala.
3. Lipiți variabilele.
4. Copiați baza de date Postgres. Figala compară numărul de rânduri al fiecărui tabel.
5. Verificați aplicația la adresa ei Figala.
6. Schimbați domeniul, numai după ce aprobați acest lucru.

În panoul de control, aceasta este pagina **Migrare** a organizației dumneavoastră (Începeți → Prin migrare). Tot ce este descris
mai jos funcționează și cu [API-ul](/docs/api), deci un agent poate face același lucru.

## Raportul de compatibilitate

Figala citește repository-ul și listează ce nu va funcționa la fel în afara vechii platforme. Fiecare constatare conține
tiparul, fișierele și înlocuitorul:

| Constatare | Înlocuitor pe Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Pachetul `pg` cu `DATABASE_URL`, o bază de date Valkey cu `REDIS_URL`, stocare de fișiere cu orice client S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Măsoară numai pe Vercel: eliminați-le sau implementați șablonul Umami |
| `export const runtime = 'edge'` | Ștergeți linia: Figala rulează Node, ruta funcționează la fel |
| Redirecționări, rescrieri și antete din `vercel.json` | Cele ale framework-ului (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| Joburi cron din `vercel.json` | Un serviciu cron în `figala.toml` |
| Funcții din `api/` (Vercel, fără Next.js), `netlify/functions/` | Rute ale aplicației sau un serviciu separat |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; formularul este gestionat de aplicație, iar mesajul este trimis cu [e-mailul aplicației](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Servicii și baze de date în [`figala.toml`](/docs/figala-toml) |
| `docker-compose.yml` | Convertit în `figala.toml` pentru dumneavoastră: [Implementarea dintr-un fișier Docker Compose](/docs/docker-compose) |
| `process.env.VERCEL_URL` și alte variabile ale platformei | Propria dumneavoastră variabilă sau adresa serviciului |

Porniți un raport dintr-un repository aflat în instalarea GitHub a organizației dumneavoastră (Figala doar îl citește):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Sau trimiteți fișierele în sine (`files`: cale → conținut, cel mult 300 de fișiere și 2 MB), de exemplu dintr-un dosar local
care nu este pe GitHub. Citiți din nou raportul oricând cu `GET /v1/imports/{id}/report`; constatările se află în
`findings`, fiecare cu `id`, `rule`, `severity` (`warning` sau `info`), `pattern`, `files` și `replacement` (în engleză;
panoul de control îl afișează în limba dumneavoastră).

## Variabile

Lipiți fișierul `.env` al vechii platforme într-un serviciu cu `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Fiecare valoare este stocată ca secret. Variabilele proprii ale vechii platforme
sunt omise: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` și
`FIGALA_*`. Răspunsul listează cheile, niciodată valorile. Următoarea implementare (deployment) pornește cu ele.

## Baza de date

Figala copiază o bază de date Postgres într-o bază de date Postgres a proiectului cu `pg_dump` și `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- Baza de date țintă trebuie să fie pregătită. Tabelele ei cu aceleași nume sunt înlocuite, așa că copiați într-o bază de date nouă.
- Se transferă schema, datele, secvențele, indecșii, vizualizările și constrângerile. Proprietarii și drepturile acordate nu se transferă:
  totul aparține utilizatorului propriu al bazei de date.
- Dacă sursa folosește extensii, activați-le mai întâi în baza de date țintă ([Baze de date](/docs/databases)).
- Vechea bază de date trebuie să accepte conexiuni din internet cu parolă (majoritatea furnizorilor au un șir de
  conexiune pentru aceasta).
- Importul rulează în fundal. `GET /v1/imports/{id}` afișează `database.status`: `queued`, `running`, apoi `done`
  cu numărul de tabele și de rânduri din ambele părți sau `failed` cu eroarea. Un tabel al cărui număr de rânduri diferă este
  listat, iar importul este considerat eșuat.
- Șirul de conexiune este stocat criptat și este șters la încheierea importului.

MariaDB, Valkey și alte baze de date nu se copiază în acest mod: exportați de la vechiul furnizor și importați cu
instrumentele proprii ale bazei de date.

## Mai întâi adresa figala.app, apoi domeniul

Aplicația rulează la adresa ei Figala (`<service>--<project>.figala.app`) în timp ce vechea platformă continuă să deservească domeniul.
Când totul funcționează acolo, adăugați domeniul la serviciu și modificați înregistrările așa cum este descris în
[Domenii proprii](/docs/domains). Până atunci, nimic nu se mută.

## De pe Val Town

Val Town încetează să ruleze val-uri la 10 ianuarie 2027; codul este disponibil numai pentru citire din 10 decembrie 2026
([anunț](https://blog.val.town/winding-down), 10 noiembrie 2026). Un val se mută pe Figala ca o mică aplicație Deno sau
Node. Handler-ul rămâne așa cum este; numai linia care îl servește este nouă.

**1. Obțineți codul.** Clonați fiecare val cu CLI-ul `vt` al Val Town (`deno install -grAf jsr:@valtown/vt`, apoi `vt clone <val>`)
sau folosiți sincronizarea lui cu GitHub. Importurile din `https://esm.town/v/…` se încarcă de pe Val Town și încetează să funcționeze odată cu acesta: copiați fișierele respective
în proiect.

**2. Serviți handler-ul HTTP.** Fișierul HTTP al unui val exportă o funcție de la `Request` la `Response` (o aplicație Hono exportă
`app.fetch`). Adăugați lângă el `main.ts` și un `deno.json` cu un task de pornire:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Importurile `npm:` și `jsr:` funcționează ca pe Val Town. Implementați dosarul cu `figala deploy` (sau cu încărcarea din panoul de control);
build-ul recunoaște fișierul `deno.json`. Val Town însuși recomandă Node pe termen lung, deoarece și găzduirea proprie a Deno este în curs de
închidere: același handler rulează pe Node cu `@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. Ce înlocuiește biblioteca standard a Val Town:**

| Pe Val Town | Pe Figala |
|---|---|
| `std/sqlite` (libSQL) | o [bază de date Postgres](/docs/databases), cu schema rescrisă pentru Postgres (un dump SQLite nu se încarcă în Postgres ca atare); sau pachetul `@libsql/client` cu un fișier SQLite pe un [volum](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | [stocare de fișiere](/docs/storage) cu orice client S3 |
| `std/email` (trimitere) | [e-mailul aplicației](/docs/email) prin SMTP; primirea de e-mailuri la o adresă (`@valtown.email`) nu are echivalent pe Figala |
| Val-uri cron | un serviciu `cron` în [`figala.toml`](/docs/figala-toml): programarea este în UTC, ca pe Val Town; apelați handler-ul din comandă și păstrați dumneavoastră `lastRunAt` dacă val-ul îl folosea |
| Variabile de mediu | [variabile](/docs/variables) (`figala env set KEY=value`); `Deno.env.get` le citește |

**4. Adresa.** O adresă `*.val.run` nu mai poate fi direcționată în altă parte (redirecționările Val Town au putut fi setate până la
10 decembrie 2026). Webhook-urile și linkurile care o folosesc au nevoie de noua adresă; un domeniu propriu se mută așa cum este descris în
[Domenii proprii](/docs/domains). Pe planul gratuit, aplicația intră în repaus după 15 minute fără cereri și se reactivează la
următoarea.

## Creditul de migrare

Încărcați ultima factură a vechiului furnizor (PDF, cel mult 5 MB) cu `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rolul de proprietar sau de facturare). După ce un administrator Figala o aprobă, primiți sub formă de credit
taxele pe două luni: la un plan lunar, o reducere de 100% timp de două luni, iar la un plan anual, taxele pe două luni în sold. Se acordă o singură dată per
organizație.

## Cu un agent

Dați agentului dumneavoastră raportul și această pagină, de exemplu: „Citește figala.dev/docs/migrate și fă modificările din raportul de
compatibilitate Figala în acest repository; raportul este `GET /v1/imports/<id>/report`.” Panoul de control are această propoziție
gata de copiat. Schimbarea domeniului rămâne în sarcina dumneavoastră.
