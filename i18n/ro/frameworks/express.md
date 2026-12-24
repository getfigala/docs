---
description: Implementați (deploy) o aplicație Express cu PostgreSQL pe servere din UE: fișierul figala.toml testat, migrările înainte de fiecare versiune, setarea pentru proxy, limitele și ce este de făcut în caz de eșec.
updated: 2026-12-24
source: frameworks/express.md
source_hash: 4007c24b1d0a33c1
translation: machine
---
# Implementarea (deployment) unei aplicații Express (Node.js) pe Figala

Figala rulează aplicația dumneavoastră Express ca server Node cu funcționare continuă în UE, cu o bază de date PostgreSQL administrată, domenii proprii
și e-mail. Acest ghid a fost verificat cu Express 5.3 și pg 8.23 pe Node 24 la 2026-12-24. Aceiași pași funcționează pentru Fastify,
Hono sau un server `node:http` simplu.

Planul gratuit rulează o aplicație cu propria bază de date PostgreSQL, fără card; aplicația intră în repaus după 15 minute fără cereri și repornește la
următoarea cerere. Pro costă €12 pe lună per proiect, fără TVA: fără repaus, un domeniu propriu, restaurare la orice secundă din ultimele 14 zile
([prețuri](https://figala.dev/pricing.md)).

## Implementare (deployment)

- **Din folderul dumneavoastră:** `npx figala deploy`. CLI împachetează folderul fără `.env*`, `.git` și pachetele instalate, îi face build-ul și
  așteaptă până când aplicația este online. Fără cont, o implementează oricum și afișează un link pentru revendicarea aplicației.
- **Din GitHub:** conectați repository-ul (`figala git connect owner/name` sau `connect_git`); fiecare push pe branch
  declanșează o implementare (deployment), iar cu planul Pro fiecare pull request primește o previzualizare cu propria adresă.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy express --repo my-app`.

Figala face build-ul cu Railpack: acesta detectează npm, pnpm, yarn sau bun din lockfile, versiunea Node din `engines.node`
și rulează `install`, `build` (dacă există) și `start` din `package.json`.

## Configurare

Acest `figala.toml` din rădăcina repository-ului este cel pe care l-am rulat:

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

- `predeploy` rulează o dată per implementare (deployment), cu imaginea nouă, înainte de comutarea traficului; dacă eșuează, versiunea veche continuă
  să servească traficul. Puneți aici instrumentul dumneavoastră de migrare: `npx prisma migrate deploy`, `npx drizzle-kit migrate`, `npx knex migrate:latest`.

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, traficul nu este comutat către versiunea nouă.
## Express pe Figala

- **Ascultați pe portul pe care vi-l dă Figala**, pe toate interfețele:

  ```js
  import express from "express";
  import pg from "pg";

  const pool = new pg.Pool({ connectionString: process.env.DATABASE_URL });
  const app = express();
  app.set("trust proxy", 1); // req.protocol is "https" behind Figala's proxy

  app.get("/health", async (req, res) => {
    await pool.query("select 1");
    res.json({ ok: true });
  });

  app.listen(process.env.PORT ?? 3000, "0.0.0.0");
  ```

- **Fără funcții, fără pornire la rece pe Pro:** procesul rămâne activ, astfel încât conexiunile WebSocket, evenimentele trimise de server (server-sent events), temporizatoarele și cache-urile în memorie
  funcționează ca pe computerul dumneavoastră. Pe planul gratuit, aplicația intră în repaus după 15 minute fără cereri.
- **TypeScript:** adăugați un script `build` (`tsc`) și porniți rezultatul (`node dist/server.js`).
- **Procesare în fundal:** un al doilea serviciu cu propriul `start` (de exemplu `node worker.js`) în același `figala.toml` (începând cu planul
  Pro) sau un serviciu `cron`.
- **Adresa vizitatorului** se află în headerul `cf-connecting-ip`; prima valoare din `x-forwarded-for` poate fi falsificată.
- **Fișierele încărcate** nu rămân pe discul aplicației după o implementare (deployment): folosiți [stocarea de fișiere](../storage.md) sau un volum.

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică
  resursele proiectului. Mai multe: [Variabile și secrete](../variables.md).
- O variabilă nouă este un secret (mascat, care nu mai este afișat niciodată), cu excepția cazului în care numele ei are un prefix public.

## Cât durează

Aplicația noastră de test a ajuns de la `figala deploy` la o adresă online în 4 minute și 26 de secunde la 2026-12-24, la primul build Node al proiectului.
Build-urile ulterioare reutilizează pachetele instalate.

## În caz de eșec

- `figala deploy --json` returnează cauza și o soluție; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: aplicația ascultă pe `localhost` sau pe un port fix în loc de `PORT`, scriptul `start` lipsește sau un pachet de care
  serverul are nevoie se află doar în `devDependencies`.
- Loguri: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
- Valorile în care trebuie să se încadreze orice aplicație (dimensiunea cererii, memoria pentru build, sandboxul): [Limite](../limits.md).
