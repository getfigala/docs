---
description: Mutați o aplicație pe Figala de pe Vercel, Netlify, Railway, Render, Heroku, Koyeb, Lovable, Bolt sau Val Town: raportul de compatibilitate cu înlocuitorul pentru fiecare constatare, variabilele, baza de date Postgres cu verificarea numărului de rânduri, adresa figala.app și schimbarea domeniului.
nav: Migrare de pe altă platformă
updated: 2026-12-21
source: migrate.md
source_hash: f3bd7ea6c06df176
translation: machine
---
# Migrarea de pe altă platformă

O migrare are șase pași. Vechea platformă continuă să deservească utilizatorii dumneavoastră până la ultimul pas:

1. Alegeți platforma sursă și repository-ul.
2. Citiți **raportul de compatibilitate**: ce anume din cod este legat de vechea platformă, împreună cu înlocuitorul pe Figala.
3. Lipiți variabilele.
4. Copiați baza de date Postgres. Figala compară numărul de rânduri al fiecărui tabel.
5. Verificați aplicația la adresa ei Figala.
6. Schimbați domeniul, doar după ce aprobați acest lucru.

În panoul de control, aceasta este pagina **Migrare** a organizației dumneavoastră (Primii pași → Prin migrare). Tot ce
urmează funcționează și cu [API](/docs/api), astfel încât un agent poate face același lucru.

## Raportul de compatibilitate

Figala citește repository-ul și listează ce nu va funcționa la fel în afara vechii platforme. Fiecare constatare are
tiparul, fișierele și înlocuitorul:

| Constatare | Înlocuitor pe Figala |
|---|---|
| `@vercel/postgres`, `@vercel/kv`, `@vercel/blob` | Pachetul `pg` cu `DATABASE_URL`, o bază de date Valkey cu `REDIS_URL`, stocare de fișiere cu orice client S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | Măsoară doar pe Vercel: eliminați-le sau implementați șablonul Umami |
| `export const runtime = 'edge'` | Ștergeți linia: Figala rulează Node, ruta funcționează la fel |
| Redirecționările, rescrierile și antetele din `vercel.json` | Cele ale framework-ului (Next.js: `redirects()`, `rewrites()`, `headers()`) |
| Joburile cron din `vercel.json` | Un serviciu cron în `figala.toml` |
| Funcțiile `api/` (Vercel, fără Next.js), `netlify/functions/` | Rute ale aplicației sau un serviciu separat |
| `netlify.toml`, Netlify Forms, `@netlify/*` | `figala.toml`; formularul gestionat de aplicație, e-mailul trimis cu [e-mailul aplicației](/docs/email) |
| `Procfile`, `app.json`, `railway.json`, `render.yaml` | Servicii și baze de date în [`figala.toml`](/docs/figala-toml) |
| `process.env.VERCEL_URL` și alte variabile ale platformei | O variabilă proprie sau adresa serviciului |

Porniți un raport dintr-un repository din instalarea GitHub a organizației dumneavoastră (Figala doar îl citește):

```bash
curl -X POST https://figala.dev/v1/imports \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"source": "vercel", "repo": "owner/repo", "project_id": "<project id>"}'
```

Sau trimiteți fișierele propriu-zise (`files`: cale → conținut, cel mult 300 de fișiere și 2 MB), de exemplu dintr-un folder local
care nu este pe GitHub. Citiți din nou raportul oricând cu `GET /v1/imports/{id}/report`; constatările se află în
`findings`, fiecare cu `id`, `rule`, `severity` (`warning` sau `info`), `pattern`, `files` și `replacement` (în engleză;
panoul de control îl afișează în limba dumneavoastră).

## Variabile

Lipiți fișierul `.env` al vechii platforme într-un serviciu cu `POST /v1/imports/{id}/variables`
(`{"service_id": "…", "env": "KEY=value\n…"}`). Fiecare valoare este stocată ca secret. Variabilele proprii ale vechii platforme
sunt omise: `VERCEL_*`, `NETLIFY_*`, `RAILWAY_*`, `RENDER_*`, `HEROKU_*`, `KOYEB_*`, `PORT`, `NODE_ENV` și
`FIGALA_*`. Răspunsul listează cheile, niciodată valorile. Următoarea implementare pornește cu ele.

## Baza de date

Figala copiază o bază de date Postgres într-o bază de date Postgres a proiectului cu `pg_dump` și `pg_restore`:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host:5432/db?sslmode=require"}'
```

- Baza de date țintă trebuie să fie gata. Tabelele ei cu aceleași nume sunt înlocuite, așa că copiați într-o bază de date nouă.
- Se transferă schema, datele, secvențele, indexurile, vederile și constrângerile. Proprietarii și permisiunile nu:
  totul aparține utilizatorului propriu al bazei de date.
- Dacă sursa folosește extensii, activați-le mai întâi în baza de date țintă ([Baze de date](/docs/databases)).
- Vechea bază de date trebuie să accepte conexiuni de pe internet cu parolă (majoritatea furnizorilor oferă un șir de conexiune
  pentru acest lucru).
- Importul rulează în fundal. `GET /v1/imports/{id}` afișează `database.status`: `queued`, `running`, apoi `done`
  cu numărul de tabele și de rânduri de ambele părți, sau `failed` cu eroarea. Un tabel al cărui număr de rânduri diferă este
  listat, iar importul este considerat eșuat.
- Șirul de conexiune este stocat criptat și este șters la încheierea importului.

MariaDB, Valkey și alte baze de date nu sunt copiate în acest mod: exportați datele de la vechiul furnizor și importați-le cu
instrumentele proprii ale bazei de date.

## Mai întâi adresa figala.app, apoi domeniul

Aplicația rulează la adresa ei Figala (`<service>--<project>.figala.app`), în timp ce vechea platformă continuă să deservească domeniul.
Când totul funcționează acolo, adăugați domeniul la serviciu și modificați înregistrările așa cum descrie
[Domenii proprii](/docs/domains). Până nu faceți acest lucru, nu se mută nimic.

## De pe Val Town

Val Town oprește rularea val-urilor pe 10 ianuarie 2027; codul este doar în citire din 10 decembrie 2026
([anunț](https://blog.val.town/winding-down), 10 noiembrie 2026). Un val se mută pe Figala ca o mică aplicație Deno sau Node.
Handler-ul rămâne așa cum este; doar linia care îl servește este nouă.

**1. Obțineți codul.** Clonați fiecare val cu CLI-ul `vt` al Val Town (`deno install -grAf jsr:@valtown/vt`, apoi `vt clone <val>`)
sau folosiți sincronizarea sa cu GitHub. Importurile din `https://esm.town/v/…` se încarcă de pe Val Town și încetează să funcționeze odată cu acesta: copiați acele fișiere
în proiect.

**2. Serviți handler-ul HTTP.** Fișierul HTTP al unui val exportă o funcție de la `Request` la `Response` (o aplicație Hono exportă
`app.fetch`). Adăugați `main.ts` lângă el și un `deno.json` cu o sarcină de pornire:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Importurile `npm:` și `jsr:` funcționează ca pe Val Town. Implementați folderul cu `figala deploy` (sau prin încărcare din panoul de control);
build-ul recunoaște `deno.json`. Val Town însuși recomandă Node pe termen lung, deoarece și găzduirea proprie a Deno se închide treptat:
același handler rulează pe Node cu `@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

**3. Ce înlocuiește biblioteca standard a Val Town:**

| Pe Val Town | Pe Figala |
|---|---|
| `std/sqlite` (libSQL) | o [bază de date Postgres](/docs/databases), cu schema rescrisă pentru Postgres (un dump SQLite nu se încarcă în Postgres așa cum este); sau pachetul `@libsql/client` cu un fișier SQLite pe un [volum](/docs/figala-toml) (`file:/data/app.db`) |
| `std/blob` | [stocare de fișiere](/docs/storage) cu orice client S3 |
| `std/email` (trimitere) | [e-mailul aplicației](/docs/email) prin SMTP; primirea de e-mailuri la o adresă (`@valtown.email`) nu are echivalent pe Figala |
| Val-uri cron | un serviciu `cron` în [`figala.toml`](/docs/figala-toml): programarea este în UTC, ca pe Val Town; apelați handler-ul din comandă și gestionați chiar dumneavoastră `lastRunAt` dacă val-ul îl folosea |
| Variabile de mediu | [variabile](/docs/variables) (`figala env set KEY=value`); `Deno.env.get` le citește |

**4. Adresa.** O adresă `*.val.run` nu mai poate fi direcționată în altă parte (redirecționările Val Town puteau fi setate până la
10 decembrie 2026). Webhook-urile și linkurile care o folosesc au nevoie de noua adresă; un domeniu propriu se mută așa cum descrie
[Domenii proprii](/docs/domains). Pe planul gratuit, aplicația intră în repaus după 15 minute fără cereri și se trezește la
următoarea cerere.

## Credit de migrare

Încărcați ultima factură a vechiului furnizor (PDF, cel mult 5 MB) cu `PUT /v1/imports/{id}/invoice`
(`content-type: application/pdf`, rol de proprietar sau de facturare). După ce un administrator Figala o aprobă, primiți taxele pentru două luni ca
credit: la un plan lunar, reducere de 100% timp de două luni; la un plan anual, taxele pentru două luni adăugate la sold. Se acordă o singură dată per
organizație.

## Cu un agent

Dați agentului dumneavoastră raportul și această pagină, de exemplu: „Citește figala.dev/docs/migrate și fă modificările din raportul
de compatibilitate Figala în acest repository; raportul este `GET /v1/imports/<id>/report`.” Panoul de control are această propoziție
gata de copiat. Schimbarea domeniului rămâne în sarcina dumneavoastră.
