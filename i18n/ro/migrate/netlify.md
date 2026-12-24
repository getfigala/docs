---
description: Mutați un site sau o aplicație de pe Netlify pe Figala: netlify.toml, Netlify Functions și Forms, variabilele de mediu, funcțiile programate, baza de date, domeniul și ce este diferit.
nav: De pe Netlify
updated: 2026-12-24
source: migrate/netlify.md
source_hash: 1c13d6ec50b0753b
translation: machine
---
# Migrarea de pe Netlify

Un site static se mută pe Figala cu două linii de configurare. O aplicație cu o parte de server rulează ca un singur server cu funcționare continuă, în loc de
funcții. Funcțiile, formularele și funcțiile programate necesită o mică modificare în cod.

Aplicația veche continuă să vă servească utilizatorii până la ultimul pas, deci vă puteți opri în orice moment. Această pagină este scrisă de Figala; ceea ce
spune despre Netlify a fost citit în documentația proprie a Netlify la 24 decembrie 2026 ([surse](#sources)).

## 1. Verificați codul

Porniți un [raport de compatibilitate](../migrate.md#the-compatibility-report): acesta citește repository-ul și enumeră fiecare dintre elementele de mai jos, împreună cu fișierele.

| Pe Netlify | Pe Figala |
|---|---|
| `[build] command` | `build`, numai dacă cea detectată nu este corectă |
| `[build] publish` al unui site static | un serviciu cu `type = "static"`; directorul de ieșire al build-ului este recunoscut |
| `[build] base` | `root` |
| `netlify/functions/` | rute ale aplicației (route handlers din Next.js, Express, Hono) sau un serviciu separat |
| `schedule` al unei funcții | un serviciu cu `type = "cron"`, `schedule` (UTC pe ambele) și o `command`; limita de 30 de secunde dispare |
| `netlify/edge-functions/` | middleware sau rute pe Node |
| `[[redirects]]`, `[[headers]]` | cele proprii framework-ului |
| Netlify Forms (`data-netlify="true"`) | o rută care preia formularul și îl trimite prin [e-mailul aplicației](../email.md) |
| Netlify Blobs | [stocare de fișiere](../storage.md) cu orice client S3 |
| `URL`, `DEPLOY_PRIME_URL` | o variabilă proprie |

`figala.toml` pentru un site static:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
type = "static"
primary = true
```

Pentru o aplicație cu un server și un job programat:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.hourly]
type = "cron"
schedule = "0 * * * *"
command = "node jobs/hourly.js"

[services.hourly.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Apoi rulați `npx figala deploy`. Eliminați adaptorul Netlify al framework-ului (`@netlify/plugin-nextjs`, `@astrojs/netlify` și altele similare) și folosiți adaptorul
Node al acestuia; [ghidurile pentru framework-uri](../frameworks/README.md) arată cum.

## 2. Mutați variabilele

```bash
netlify env:list --plain --context production > .env
```

Netlify nu returnează valoarea unei variabile marcate ca secret: obțineți aceste valori de acolo de unde provin sau creați unele noi. Apoi:

```bash
figala env push .env
```

Fiecare valoare este stocată ca secret; cu un agent, comanda este `set_env`. Fără `--context production`, Netlify scrie valorile pentru dezvoltarea locală. Ștergeți fișierul `.env` când ați terminat.

## 3. Copiați baza de date Postgres

Dacă datele dumneavoastră sunt la alt furnizor (Neon, Supabase), le puteți lăsa acolo și puteți muta doar variabila. Pentru o bază de date Netlify Database, comanda următoare afișează
șirul de conexiune cu parola:

```bash
netlify database status --branch production --show-credentials
```

Documentația Netlify nu precizează dacă adresa respectivă răspunde din afara Netlify. Încercați-o mai întâi cu `psql`. Dacă răspunde:

Figala copiază baza de date pentru dumneavoastră și compară numărul de rânduri din fiecare tabel de pe ambele părți. În panou, aceasta este pagina
**Migration**; cu API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<the connection string>"}'
```

`<id>` este cel al raportului de compatibilitate ([cum porniți unul](../migrate.md#the-compatibility-report)). Șirul de conexiune este
stocat criptat și este șters când copierea se încheie.

Copia este un instantaneu: rândurile scrise ulterior în baza de date veche nu sunt preluate. Puneți aplicația veche în modul doar citire sau în modul de mentenanță
pentru copia finală sau copiați o dată pentru testare și încă o dată chiar înainte de comutare, într-o bază de date nouă. Dacă baza de date veche folosește extensii
(`pgvector`, `postgis`), enumerați-le mai întâi în `figala.toml` ([Baze de date](../databases.md#postgres-only)).

## 4. Verificați, apoi comutați domeniul

Aplicația rulează mai întâi la `<project>.figala.app`. Când totul funcționează acolo:

```bash
figala domains add www.example.com --migration
```

`--migration` pregătește certificatul înainte ca traficul să fie mutat ([mutarea unui domeniu online](../domains.md#moving-a-live-domain-without-downtime)). La furnizorul dumneavoastră de DNS, înlocuiți înregistrarea `CNAME` către `….netlify.app` cu cea pe care o afișează Figala; pentru un domeniu rădăcină, eliminați înregistrarea `A` `75.2.60.5`
și urmați [domeniul rădăcină (apex)](../domains.md#the-apex-domain-examplecom). Dacă serverele de nume sunt ale Netlify, mutați mai întâi zona la un furnizor de DNS: Figala
nu găzduiește zone DNS.

Păstrați aplicația veche câteva zile. Pentru a vă întoarce, îndreptați din nou înregistrarea către adresa veche.

## Ce este diferit

- **Un server, nu funcții:** WebSocket funcționează, memoria se păstrează între cereri, iar o cerere nu este întreruptă la limita de timp a unei funcții;
  primul octet trebuie să sosească în 125 de secunde.
- **Un preț fix, fără credite.** Netlify contorizează lățimea de bandă, calculul și cererile în credite. Pe Figala, Pro costă €12 pe lună fără TVA per proiect, cu
  baza de date, 2,500 de e-mailuri și 500 GB de trafic incluse, și fără taxă de depășire ([prețuri](https://figala.dev/pricing.md)).
- **Dacă aveți doar un site static**, planul gratuit al Netlify poate fi tot ce vă trebuie: se oprește la 300 de credite pe lună și servește dintr-o rețea globală.
  Figala servește fișierele statice din Nürnberg prin edge-ul Cloudflare.
- **Fără split testing, fără editor vizual, fără serviciu de identitate.**

## Cu un agent AI

Lipiți acest text în Claude Code, Codex, Cursor sau alt agent, în repository-ul aplicației:

<!-- prompt -->

> Mută această aplicație de pe Netlify pe Figala. Citește mai întâi https://figala.dev/agents.md și https://figala.dev/docs/migrate/netlify.md. Scrie
> figala.toml, fă implementarea (deploy) și anunță-mă înainte să copiezi baza de date sau să modifici DNS.

<!-- /prompt -->

## Surse

Citite la 24 decembrie 2026:

- [Configurarea bazată pe fișiere](https://docs.netlify.com/build/configure-builds/file-based-configuration)
- [Variabile de mediu](https://docs.netlify.com/build/environment-variables/get-started)
- [Valori secrete](https://docs.netlify.com/build/environment-variables/secrets-controller)
- [Funcții programate](https://docs.netlify.com/build/functions/scheduled-functions)
- [CLI pentru Netlify Database](https://docs.netlify.com/build/data-and-storage/netlify-database/cli)
- [DNS extern](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns)
- [Actualizări ale prețurilor, aprilie 2026](https://www.netlify.com/changelog/2026-04-14-pricing-updates-april-2026/)
