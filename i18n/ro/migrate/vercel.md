---
description: Mutați o aplicație Next.js sau de alt tip de la Vercel la Figala: ce se schimbă în cod, variabilele de mediu, baza de date Postgres, joburile cron, domeniul și ce este diferit pe un server care rulează permanent.
nav: De la Vercel
updated: 2026-12-24
source: migrate/vercel.md
source_hash: 000a9c048a507fde
translation: machine
---
# Migrarea de la Vercel

Pe Vercel, rutele dumneavoastră rulează ca funcții; pe Figala, aplicația este un singur server Node care rulează permanent. Majoritatea aplicațiilor Next.js se mută fără modificări de cod. Ceea ce
necesită lucru este ce a fost construit pe serviciile proprii ale Vercel.

Aplicația veche continuă să vă servească utilizatorii până la ultimul pas, așa că vă puteți opri în orice moment. Această pagină este scrisă de Figala; ceea ce
spune despre Vercel a fost citit în documentația proprie a Vercel la 24 decembrie 2026 ([surse](#sources)).

## 1. Verificați codul

Porniți un [raport de compatibilitate](../migrate.md#the-compatibility-report): acesta citește repository-ul și enumeră fiecare dintre elementele de mai jos, împreună cu fișierele.

| Pe Vercel | Pe Figala |
|---|---|
| Next.js, Nuxt, Astro, SvelteKit, React Router | serverul propriu al frameworkului; consultați [ghidurile pentru frameworkuri](../frameworks/README.md) |
| `export const runtime = "edge"` | ștergeți linia: ruta rulează pe Node |
| funcții `api/` fără framework | rute ale unui server mic (Express, Hono) |
| `crons` în `vercel.json` | un serviciu cu `type = "cron"`, `schedule` (UTC pe ambele) și un `command`; Vercel apelează o cale, Figala rulează o comandă |
| `redirects`, `rewrites`, `headers` în `vercel.json` | cele proprii frameworkului (`next.config`) |
| `maxDuration` | nu este necesar: primul octet trebuie să sosească în 125 de secunde, un job poate rula timp de o oră |
| `@vercel/postgres` | pachetul `pg` cu `DATABASE_URL` |
| `@vercel/kv` | Valkey cu `REDIS_URL` |
| `@vercel/blob` | [stocare de fișiere](../storage.md) cu orice client S3 |
| `@vercel/analytics`, `@vercel/speed-insights` | eliminați-le sau implementați (deploy) șablonul Umami |
| `VERCEL_URL`, `VERCEL_ENV` | o variabilă proprie |
| implementări (deployments) de previzualizare | [previzualizări](../previews.md) pentru fiecare pull request, începând cu planul Pro |

`figala.toml` pentru o aplicație Next.js cu un job zilnic:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.daily]
type = "cron"
schedule = "0 5 * * *"
command = "node scripts/daily.mjs"

[services.daily.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Apoi `npx figala deploy`. [Ghidul Next.js](../frameworks/nextjs.md) conține detaliile: imagini, cache, output standalone.

## 2. Mutați variabilele

```bash
vercel env pull .env --environment=production
```

Vercel nu returnează valoarea unui **Secret**: fișierul conține în acel loc un substituent. Obțineți aceste valori de acolo de unde provin (Stripe,
furnizorul dumneavoastră de e-mail) sau creați altele noi, acesta fiind un moment potrivit pentru a le roti. Eliminați și `DATABASE_URL` sau `POSTGRES_URL` dacă baza de date se mută. Apoi:

```bash
figala env push .env
```

Fiecare valoare este stocată ca secret; cu un agent, comanda este `set_env`. Valorile `NEXT_PUBLIC_*` sunt incluse la build în codul pentru browser: au nevoie de un build, iar `figala deploy` face unul. Ștergeți fișierul `.env` când ați terminat.

## 3. Copiați baza de date Postgres

Vercel nu mai are un Postgres propriu din decembrie 2024: baza dumneavoastră de date se află la Neon, Supabase sau alt furnizor din Marketplace. O puteți lăsa
acolo și puteți muta doar variabila. Dacă o doriți lângă aplicație, folosiți adresa **directă** a furnizorului, nu pe cea cu pooling:

Figala copiază baza de date pentru dumneavoastră și compară numărul de rânduri din fiecare tabel pe ambele părți. În panou, aceasta este
pagina **Migration**; cu API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` este cel al raportului de compatibilitate ([cum porniți unul](../migrate.md#the-compatibility-report)). Șirul de conexiune este
stocat criptat și șters când copierea se încheie.

Copia este un instantaneu: rândurile scrise în baza de date veche după realizarea ei nu sunt transferate. Puneți aplicația veche în modul doar citire sau în modul de mentenanță
pentru copia finală sau copiați o dată pentru testare și încă o dată chiar înainte de comutare, într-o bază de date nouă. Dacă baza de date veche folosește extensii
(`pgvector`, `postgis`), enumerați-le mai întâi în `figala.toml` ([Baze de date](../databases.md#postgres-only)).

## 4. Verificați, apoi comutați domeniul

Aplicația rulează mai întâi la `<project>.figala.app`. Când totul funcționează acolo:

```bash
figala domains add www.example.com --migration
```

`--migration` pregătește certificatul înainte ca traficul să se mute ([mutarea unui domeniu online](../domains.md#moving-a-live-domain-without-downtime)). La furnizorul dumneavoastră de DNS, înlocuiți înregistrarea `CNAME` a Vercel sau înregistrarea `A` a acestuia, în cazul unui domeniu rădăcină, cu ceea ce afișează Figala. Dacă serverele de nume ale domeniului sunt
cele ale Vercel, mutați mai întâi zona la un furnizor de DNS: Figala nu administrează zone DNS.

Păstrați aplicația veche câteva zile. Pentru a reveni, îndreptați din nou înregistrarea către adresa veche.

## Ce este diferit

- **Un server, nu funcții.** Memoria se păstrează între cereri, conexiunile WebSocket funcționează și nu există pornire la rece pe un plan plătit. Se observă însă și un proces
  cu scurgeri de memorie: la atingerea limitei, acesta repornește.
- **Nicio rețea edge pentru codul dumneavoastră.** Cererile sosesc prin edge-ul Cloudflare; codul rulează într-un singur loc, Nürnberg, în Germania.
- **Un preț fix per proiect, nu per utilizator.** Pro costă €12 pe lună fără TVA, cu baza de date inclusă.
  [Figala vs Vercel](https://figala.dev/compare/vercel) calculează trei scenarii de utilizare linie cu linie, inclusiv acolo unde Vercel este mai ieftin.
- **Planul gratuit permite utilizarea comercială.** Planul Hobby al Vercel este destinat utilizării personale, necomerciale.

## Două luni de credit

Cu ultima dumneavoastră factură Vercel primiți drept credit două luni de tarife Figala, o singură dată per organizație: [cum o
trimiteți](../migrate.md#migration-credit).

## Cu un agent AI

Lipiți acest text în Claude Code, Codex, Cursor sau alt agent, în repository-ul aplicației:

<!-- prompt -->

> Mută această aplicație de la Vercel la Figala. Citește mai întâi https://figala.dev/agents.md și https://figala.dev/docs/migrate/vercel.md. Scrie
> figala.toml, implementează (deploy) aplicația și anunță-mă înainte de a copia baza de date sau de a modifica DNS.

<!-- /prompt -->

## Surse

Citite la 24 decembrie 2026:

- [vercel env](https://vercel.com/docs/cli/env)
- [Variabile de mediu sensibile](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Postgres pe Vercel](https://vercel.com/docs/postgres)
- [Joburi cron](https://vercel.com/docs/cron-jobs)
- [Durata funcțiilor](https://vercel.com/docs/functions/configuring-functions/duration)
- [Variabile de mediu de sistem](https://vercel.com/docs/environment-variables/system-environment-variables)
- [Adăugarea unui domeniu](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Termenii serviciului: planul Hobby](https://vercel.com/legal/terms)
