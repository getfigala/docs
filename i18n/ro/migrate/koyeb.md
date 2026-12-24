---
description: Mutați o aplicație de pe Koyeb pe Figala: serviciile și porturile în figala.toml, variabilele de mediu, baza de date Postgres, domeniul și ce s-a schimbat la Koyeb în 2026.
nav: De la Koyeb
updated: 2026-12-24
source: migrate/koyeb.md
source_hash: 3d97b5de7155e084
translation: machine
---
# Migrarea de la Koyeb

Koyeb s-a alăturat Mistral AI în februarie 2026 și a anunțat că planul său Starter dispare pentru utilizatorii noi, în timp ce organizațiile existente păstrează
ceea ce au. Dacă doriți să mutați o aplicație web și baza ei de date Postgres, aceasta este calea către Figala.

Aplicația veche continuă să vă deservească utilizatorii până la ultimul pas, așa că vă puteți opri în orice moment. Această pagină este scrisă de Figala; ceea ce
spune despre Koyeb a fost citit în documentația proprie a Koyeb pe 24 decembrie 2026 ([surse](#sources)).

## 1. Scrieți figala.toml

Koyeb păstrează setările unui serviciu în panoul său de control, nu într-un fișier, așa că notați-le o dată:

| Pe Koyeb | În `figala.toml` |
|---|---|
| un Web Service | un serviciu cu `primary = true` |
| un Worker | `type = "worker"` (de la planul Pro în sus) |
| Build command, Run command | `build`, `start`; omiteți-le acolo unde comanda detectată este cea corectă |
| `web:` într-un `Procfile` | `start` |
| portul expus | `port` sau ascultați pe `PORT` |
| verificarea de stare HTTP | `health` |
| un Volume | `volume = { path = "/data", size = "1gb" }` |
| un Database Service | `[databases.db]` cu `engine = "postgres"` |
| un Secret | `figala env set KEY=value` |
| scalare automată, mai multe regiuni | nu sunt disponibile: `replicas` este un număr fix, într-o singură regiune |
| instanțe GPU | nu sunt disponibile |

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

[databases.db]
engine = "postgres"
```

Apoi `npx figala deploy`. Documentația Koyeb nu descrie nicio comandă care să ruleze înainte de implementare (deployment) și niciun cron; pe Figala acestea sunt `predeploy` și un serviciu cu
`type = "cron"`.

## 2. Mutați variabilele

În Settings ale serviciului, la **Environment variables and files**, deschideți **Bulk Edit**: acesta afișează variabilele ca linii `NAME=VALUE`. Copiați-le
într-un fișier `.env`. Pentru o valoare care provine dintr-un secret Koyeb, `koyeb secrets reveal <name>` o afișează. Omiteți adresa
bazei de date, care pe Figala provine din baza de date proprie a proiectului. Apoi:

```bash
figala env push .env
```

Fiecare valoare este stocată ca secret; cu un agent, comanda este `set_env`. Codul care citește `KOYEB_PUBLIC_DOMAIN` sau `KOYEB_APP_NAME` are nevoie de o valoare proprie, stabilită de dumneavoastră. Ștergeți fișierul `.env` când ați terminat.

## 3. Copiați baza de date Postgres

Șirul de conexiune se află în fila **Connection Details** a Database Service; pictograma cu ochi afișează parola. Păstrați `sslmode=require` la sfârșit.

Figala copiază baza de date pentru dumneavoastră și compară numărul de rânduri din fiecare tabel pe ambele părți. În panou, aceasta este pagina
**Migration**; cu API:

```bash
curl -X POST https://figala.dev/v1/imports/<id>/database \
  -H "authorization: Bearer $FIGALA_TOKEN" -H "content-type: application/json" \
  -d '{"database_id": "<target database id>", "source_url": "postgres://user:password@host/db?sslmode=require"}'
```

`<id>` este cel al raportului de compatibilitate ([cum porniți unul](../migrate.md#the-compatibility-report)). Șirul de conexiune este
stocat criptat și șters când copierea se încheie.

Manual:

```bash
pg_dump --no-owner --no-acl -f dump.sql "<the connection string>"
figala db shell -- -f dump.sql
```

`figala db shell` rulează `psql` de pe computerul dumneavoastră cu baza de date Figala, printr-un tunel; nu trebuie deschis nimic către
internet.

Copia este un instantaneu: rândurile scrise în baza de date veche după realizarea ei nu sunt transferate. Puneți aplicația veche în modul doar citire sau în modul de mentenanță
pentru copia finală sau copiați o dată pentru testare și încă o dată chiar înainte de comutare, într-o bază de date nouă. Dacă baza de date veche folosește extensii
(`pgvector`, `postgis`), enumerați-le mai întâi în `figala.toml` ([Baze de date](../databases.md#postgres-only)).

## 4. Verificați, apoi comutați domeniul

Aplicația rulează mai întâi la `<project>.figala.app`. Când totul funcționează acolo:

```bash
figala domains add www.example.com --migration
```

`--migration` pregătește certificatul înainte ca traficul să fie mutat ([mutarea unui domeniu online](../domains.md#moving-a-live-domain-without-downtime)). La furnizorul dumneavoastră de DNS, înlocuiți înregistrarea `CNAME` către `….cname.koyeb.app` cu cea afișată de Figala.

Păstrați aplicația veche câteva zile. Pentru a reveni, îndreptați din nou înregistrarea către adresa veche.

## Ce este diferit

- **Un preț fix per proiect.** Pro costă €12 pe lună fără TVA pentru până la 3 servicii în 1 GB de memorie, cu baza de date inclusă
  ([prețuri](https://figala.dev/pricing.md)).
- **Planul gratuit** rulează un serviciu web, un job cron și o bază de date Postgres fără card, inclusiv în scop comercial; aplicația intră în repaus după 15
  minute fără cereri.
- **O singură regiune**, Nürnberg în Germania, și fără GPU-uri. Pentru servirea modelelor de AI, Koyeb rămâne alegerea mai potrivită.
- **E-mailul** face parte din platformă: [e-mail al aplicației](../email.md) prin SMTP.

## Două luni de credit

Cu ultima dumneavoastră factură Koyeb primiți drept credit două luni de taxe Figala, o singură dată per organizație: [cum o
trimiteți](../migrate.md#migration-credit).

## Cu un agent AI

Lipiți acest text în Claude Code, Codex, Cursor sau alt agent, în repository-ul aplicației:

<!-- prompt -->

> Mută această aplicație de pe Koyeb pe Figala. Citește mai întâi https://figala.dev/agents.md și https://figala.dev/docs/migrate/koyeb.md. Scrie
> figala.toml, implementează (deploy) aplicația și anunță-mă înainte de a copia baza de date sau de a modifica DNS.

<!-- /prompt -->

## Surse

Citite pe 24 decembrie 2026:

- [Koyeb se alătură Mistral AI](https://www.koyeb.com/blog/koyeb-is-joining-mistral-ai-to-build-the-future-of-ai-infrastructure)
- [Variabile de mediu](https://www.koyeb.com/docs/build-and-deploy/environment-variables)
- [Build din Git](https://www.koyeb.com/docs/build-and-deploy/build-from-git)
- [Baze de date](https://www.koyeb.com/docs/databases)
- [Referința CLI Koyeb](https://www.koyeb.com/docs/build-and-deploy/cli/reference)
- [Domenii](https://www.koyeb.com/docs/run-and-scale/domains)
