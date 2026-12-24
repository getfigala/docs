---
description: Mutați o aplicație Render pe Figala: render.yaml ca figala.toml, variabilele de mediu, Render Postgres cu verificarea numărului de rânduri, joburile cron, discurile, domeniul și ce este diferit.
nav: De la Render
updated: 2026-12-24
source: migrate/render.md
source_hash: 785559d7757c4206
translation: machine
---
# Migrarea de la Render

Render și Figala descriu o aplicație în același mod: servicii web, workeri, joburi cron și o bază de date Postgres, cu o comandă de build, o
comandă de pornire și o comandă pre-deploy. Cea mai mare parte din `render.yaml` se mută linie cu linie.

Aplicația veche continuă să vă deservească utilizatorii până la ultimul pas, așa că vă puteți opri în orice moment. Această pagină este scrisă de Figala; ceea ce
spune despre Render a fost citit în documentația proprie a Render la 24 decembrie 2026 ([surse](#sources)).

## 1. Transformați render.yaml în figala.toml

| În `render.yaml` | În `figala.toml` |
|---|---|
| `type: web` | un serviciu cu `primary = true` |
| `type: worker` | `type = "worker"` (planul Pro și superioare) |
| `type: cron`, `schedule` | `type = "cron"`, `schedule` (UTC) și `command` |
| `type: pserv` (serviciu privat) | `type = "worker"` cu un `port`: celelalte servicii ajung la el, internetul nu |
| site static | `type = "static"` |
| `buildCommand` | `build`, numai dacă cea detectată nu este potrivită |
| `startCommand` | `start` |
| `preDeployCommand` | `predeploy` |
| `healthCheckPath` | `health` |
| `disk` cu `mountPath`, `sizeGB` | `volume = { path = "/data", size = "1gb" }` |
| `databases` | `[databases.db]` cu `engine = "postgres"` |
| `fromDatabase` | referința `${{db.DATABASE_URL}}` |
| `envVars` cu `sync: false` | `figala env set KEY=value` |
| `autoscaling` | nu este disponibil: `replicas` este un număr fix, de la 0 la 10 |

Un exemplu complet:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/healthz"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.report]
type = "cron"
schedule = "0 6 * * 1"
command = "node report.js"

[services.report.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Apoi `npx figala deploy`. Render așteaptă portul 10000 dacă nu specificați altceva; Figala setează `PORT`, așa că citiți această variabilă în locul unui număr
fix și ascultați pe `0.0.0.0`.

## 2. Mutați variabilele

Documentația Render descrie importul unui fișier `.env`, dar niciun export: copiați valorile din pagina **Environment** a serviciului într-un
fișier `.env`. Omiteți adresa bazei de date: pe Figala, aceasta provine din baza de date proprie a proiectului. Apoi:

```bash
figala env push .env
```

Fiecare valoare este stocată ca secret; cu un agent, comanda este `set_env`. Codul care citește `RENDER_EXTERNAL_URL`, `RENDER_EXTERNAL_HOSTNAME` sau `RENDER_GIT_COMMIT` are nevoie de o valoare definită de dumneavoastră. Ștergeți fișierul `.env` când ați terminat.

## 3. Copiați baza de date Postgres

**URL-ul extern** se află pe pagina Info a bazei de date. Render acceptă implicit conexiuni din exterior și le refuză pe cele fără SSL, așa că păstrați
`sslmode=require` la sfârșit; dacă ați restricționat adresele, permiteți accesul pe durata copierii.

Figala copiază baza de date pentru dumneavoastră și compară numărul de rânduri din fiecare tabel pe ambele părți. În panou, aceasta este pagina
**Migration**; cu API-ul:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` este cel al raportului de compatibilitate ([cum porniți unul](../migrate.md#the-compatibility-report)). Șirul de conexiune este
stocat criptat și șters când copierea se încheie.

Manual:

```bash
pg_dump --no-owner --no-acl -n public -f dump.sql "<the external URL>"
figala db shell -- -f dump.sql
```

`figala db shell` rulează `psql` de pe calculatorul dumneavoastră pe baza de date Figala, printr-un tunel; nu trebuie deschis nimic către
internet.

Copia este un instantaneu: rândurile scrise în baza de date veche după realizarea ei nu sunt transferate. Puneți aplicația veche în modul doar citire sau în modul de mentenanță
pentru copia finală ori copiați o dată pentru testare și încă o dată chiar înainte de comutare, într-o bază de date nouă. Dacă baza de date veche folosește extensii
(`pgvector`, `postgis`), enumerați-le mai întâi în `figala.toml` ([Baze de date](../databases.md#postgres-only)).

O bază de date Render Postgres gratuită expiră la 30 de zile după ce a fost creată: copiați-o înainte de acest termen. Baza de date gratuită de la Figala nu are un astfel de
termen.

## 4. Verificați, apoi comutați domeniul

Aplicația rulează mai întâi la `<project>.figala.app`. Când totul funcționează acolo:

```bash
figala domains add www.example.com --migration
```

`--migration` pregătește certificatul înainte ca traficul să fie mutat ([mutarea unui domeniu online](../domains.md#moving-a-live-domain-without-downtime)). La furnizorul dumneavoastră de DNS, înlocuiți înregistrarea `CNAME` către `….onrender.com` cu cea afișată de Figala. Pentru un domeniu rădăcină, eliminați înregistrarea `A`
`216.24.57.1` și urmați [domeniul rădăcină (apex)](../domains.md#the-apex-domain-examplecom).

Păstrați aplicația veche câteva zile. Pentru a reveni, îndreptați din nou înregistrarea către adresa veche.

## Ce este diferit

- **Prețul este per proiect, nu per serviciu.** Pro costă €12 pe lună fără TVA pentru cel mult 3 servicii în 1 GB de memorie, în care intră
  și baza de date. La Render, instanțele, baza de date și traficul peste cantitatea inclusă în plan sunt elemente separate.
  [Figala vs Render](https://figala.dev/compare/render) calculează trei scenarii linie cu linie, inclusiv acolo unde Render este mai ieftin.
- **Traficul nu este facturat.** Spațiul de lucru Hobby de la Render include 5 GB, iar traficul suplimentar costă $0.15 per GB.
- **Planul gratuit** rulează un serviciu web, un job cron și o bază de date Postgres fără card; aplicația intră în repaus după 15 minute
  fără cereri, la fel ca un serviciu web Render gratuit.
- **Fără scalare automată** și **o singură regiune**: Nürnberg, în Germania. Render are regiuni și în SUA, și în Asia.
- **E-mailul** face parte din platformă: [e-mail al aplicației](../email.md) prin SMTP, pe porturi care sunt deschise.

## Două luni de credit

Cu ultima dumneavoastră factură Render primiți drept credit tarifele Figala pentru două luni, o singură dată per organizație: [cum o
trimiteți](../migrate.md#migration-credit).

## Cu un agent AI

Lipiți acest text în Claude Code, Codex, Cursor sau alt agent, în repository-ul aplicației:

<!-- prompt -->

> Mută această aplicație de la Render la Figala. Citește mai întâi https://figala.dev/agents.md și https://figala.dev/docs/migrate/render.md. Scrie
> figala.toml, implementează aplicația (deploy) și anunță-mă înainte de a copia baza de date sau de a modifica DNS.

<!-- /prompt -->

## Surse

Citite la 24 decembrie 2026:

- [Specificația Blueprint](https://render.com/docs/blueprint-spec)
- [Variabile de mediu](https://render.com/docs/configure-environment-variables)
- [Conectarea la Render Postgres](https://render.com/docs/postgresql-creating-connecting)
- [Copii de rezervă Render Postgres](https://render.com/docs/postgresql-backups)
- [Servicii web: portul](https://render.com/docs/web-services)
- [Instanțe gratuite](https://render.com/docs/free)
- [Domenii proprii](https://render.com/docs/custom-domains)
- [Planuri noi pentru spațiile de lucru](https://render.com/blog/better-pricing-for-fast-growing-teams)
