---
description: Mutați un proiect Railway pe Figala: railway.json sau railway.toml ca figala.toml, variabilele, Postgres de pe Railway cu verificarea numărului de rânduri, volumele, cron, domeniul și ce este diferit.
nav: De la Railway
updated: 2026-12-24
source: migrate/railway.md
source_hash: daa7211fe4f24dc8
translation: machine
---
# Migrarea de la Railway

Un proiect Railway se mută pe Figala serviciu cu serviciu: aceeași comandă de pornire, același instrument de build (ambele folosesc Railpack), o singură bază de date
Postgres și variabilele sale.

Aplicația veche continuă să vă deservească utilizatorii până la ultimul pas, deci vă puteți opri în orice moment. Această pagină este scrisă de Figala; ceea ce
spune despre Railway a fost citit în documentația proprie a Railway la 24 decembrie 2026 ([surse](#sources)).

## 1. Scrieți figala.toml

Railway citește `railway.json` și `railway.toml` până la 1 ianuarie 2027; după această dată contează doar fișierul său mai nou, `.railway/railway.ts`. Dacă trebuie
oricum să rescrieți fișierul, iată ce devine fiecare cheie pe Figala:

| Pe Railway | În `figala.toml` |
|---|---|
| un serviciu al proiectului | `[services.<name>]`; cel public primește `primary = true` |
| `build.buildCommand` | `build`, doar dacă cea detectată nu este corectă |
| `deploy.startCommand` | `start` |
| `deploy.preDeployCommand` | `predeploy` |
| `deploy.healthcheckPath` | `health` |
| `deploy.cronSchedule` | un serviciu cu `type = "cron"`, `schedule` (UTC) și `command` |
| `deploy.numReplicas` | `replicas` |
| un volum | `volume = { path = "/data", size = "1gb" }` |
| serviciul Postgres | `[databases.db]` cu `engine = "postgres"` |
| serviciul Redis | `engine = "valkey"` dacă este singura bază de date sau un container Valkey alături de Postgres |
| `${{Postgres.DATABASE_URL}}` | `${{db.DATABASE_URL}}`: aceeași sintaxă, cu numele pe care l-ați dat bazei de date |
| rețeaua privată (`<service>.railway.internal`) | `<service>` ca nume de gazdă, în interiorul proiectului |

Un exemplu complet:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm start"
predeploy = "npm run db:migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[services.worker]
type = "worker"
start = "node worker.js"

[services.worker.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

Apoi `npx figala deploy`. La fel ca pe Railway, aplicația ascultă pe `PORT`. Un worker necesită planul Pro; planul gratuit rulează un singur serviciu
web și un singur job cron.

## 2. Mutați variabilele

```bash
railway variable list --kv -s <service> > .env
```

Eliminați din fișier `DATABASE_URL` și celelalte adrese ale serviciilor proprii ale Railway: pe Figala, acestea provin din resursele
proprii ale proiectului. Apoi:

```bash
figala env push .env
```

Fiecare valoare este stocată ca secret; cu un agent, se folosește `set_env`. Codul care citește `RAILWAY_PUBLIC_DOMAIN`, `RAILWAY_ENVIRONMENT_NAME` sau `RAILWAY_GIT_COMMIT_SHA` are nevoie de o valoare definită de dumneavoastră. Ștergeți fișierul `.env` când ați terminat.

## 3. Copiați baza de date Postgres

Bazele de date Railway sunt private în mod implicit. Pentru copiere, adăugați **Public Access** în Settings la serviciul Postgres, la secțiunea Networking; adresa
se află apoi în variabila `DATABASE_PUBLIC_URL`. Railway facturează traficul care iese prin aceasta. Dezactivați din nou accesul după
comutare.

Figala copiază baza de date pentru dumneavoastră și compară numărul de rânduri din fiecare tabel de ambele părți. În panou, aceasta este pagina
**Migration**; cu API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "<DATABASE_PUBLIC_URL>"}'
```

`<id>` este cel al raportului de compatibilitate ([cum porniți unul](../migrate.md#the-compatibility-report)). Șirul de conexiune este
stocat criptat și șters când copierea se încheie.

Manual:

```bash
pg_dump --no-owner --no-acl -f dump.sql "$DATABASE_PUBLIC_URL"
figala db shell -- -f dump.sql
```

`figala db shell` rulează `psql` de pe calculatorul dumneavoastră pe baza de date Figala, printr-un tunel; nimic nu trebuie deschis către
internet.

Copia este un instantaneu: rândurile scrise în baza de date veche după copiere nu sunt transferate. Puneți aplicația veche în modul doar citire sau în modul de mentenanță
pentru copia finală ori copiați o dată pentru test și încă o dată chiar înainte de comutare, într-o bază de date nouă. Dacă baza de date veche folosește extensii
(`pgvector`, `postgis`), enumerați-le mai întâi în `figala.toml` ([Baze de date](../databases.md#postgres-only)).

## 4. Verificați, apoi comutați domeniul

Aplicația rulează mai întâi la `<project>.figala.app`. Când totul funcționează acolo:

```bash
figala domains add www.example.com --migration
```

`--migration` pregătește certificatul înainte ca traficul să se mute ([mutarea unui domeniu online](../domains.md#moving-a-live-domain-without-downtime)). La furnizorul dumneavoastră de DNS, înlocuiți înregistrarea `CNAME` către Railway cu cea afișată de Figala și ștergeți înregistrarea `TXT` de verificare proprie a Railway
după comutare.

Păstrați aplicația veche câteva zile. Pentru a reveni, îndreptați din nou înregistrarea către adresa veche.

## Ce este diferit

- **Un preț fix în locul facturării după utilizare.** Railway facturează memoria, procesorul, volumul și traficul în funcție de utilizare. Pe Figala, Pro costă €12 pe lună
  fără TVA per proiect, cu baza de date inclusă, iar prețul nu crește: la atingerea limitei, aplicația încetinește sau repornește, iar dumneavoastră primiți o notificare la 80%.
  [Figala vs Railway](https://figala.dev/compare/railway) calculează trei scenarii de utilizare linie cu linie, inclusiv acolo unde Railway este mai ieftin.
- **Memoria are un plafon.** Railway permite unui serviciu să crească odată cu încărcarea. Pe Figala, serviciile unui proiect împart memoria planului: 1 GB pe Pro,
  4 GB pe Business. Pentru o aplicație cu vârfuri scurte și mari, facturarea după utilizare poate fi mai potrivită.
- **O singură regiune**, Nürnberg, în Germania.
- **E-mailul** face parte din platformă: [e-mail al aplicației](../email.md) prin SMTP.
- **Agenți:** Figala are un [server MCP găzduit](../mcp.md) și un CLI cu ieșire JSON; un agent poate implementa (deploy) înainte ca cineva să se fi autentificat, iar dumneavoastră
  [revendicați aplicația](../claim.md) printr-un link.

## Două luni de credit

Cu ultima dumneavoastră factură Railway primiți drept credit contravaloarea a două luni de tarife Figala, o singură dată per organizație: [cum o
trimiteți](../migrate.md#migration-credit).

## Cu un agent AI

Lipiți acest text în Claude Code, Codex, Cursor sau alt agent, în repository-ul aplicației:

<!-- prompt -->

> Mută această aplicație de pe Railway pe Figala. Citește mai întâi https://figala.dev/agents.md și https://figala.dev/docs/migrate/railway.md. Scrie
> figala.toml, implementează (deploy) și anunță-mă înainte de a copia baza de date sau de a modifica DNS.

<!-- /prompt -->

## Surse

Citite la 24 decembrie 2026:

- [Infrastructure as Code, cu încetarea utilizării railway.json și railway.toml](https://docs.railway.com/infrastructure-as-code)
- [Referință Config as Code](https://docs.railway.com/config-as-code/reference)
- [railway variable](https://docs.railway.com/cli/variable)
- [PostgreSQL pe Railway](https://docs.railway.com/databases/postgresql)
- [Verificările de stare și variabila PORT](https://docs.railway.com/deployments/healthchecks)
- [Lucrul cu domeniile](https://docs.railway.com/networking/domains/working-with-domains)
- [Referință pentru variabile](https://docs.railway.com/variables/reference)
