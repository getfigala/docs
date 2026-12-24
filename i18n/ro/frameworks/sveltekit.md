---
description: Implementați (deploy) o aplicație SvelteKit cu randare pe server pe servere din UE: adapter-node, fișierul figala.toml testat, acțiunile de formular în spatele proxy-ului, o bază de date PostgreSQL, limitele și ce este de făcut când implementarea eșuează.
updated: 2026-12-24
source: frameworks/sveltekit.md
source_hash: 2194f943608dce12
translation: machine
---
# Implementarea (deployment) SvelteKit pe Figala

Figala rulează aplicația dumneavoastră SvelteKit ca server Node în UE, opțional cu o bază de date PostgreSQL, domenii proprii și e-mail.
Acest ghid a fost verificat cu SvelteKit 3.3 și adapter-node 6 pe Node 24 la 2026-11-19.

Planul gratuit rulează o aplicație cu propriul PostgreSQL, fără card; aplicația intră în repaus după 15 minute fără cereri și repornește la
următoarea cerere. Pro costă 12 € pe lună per proiect, fără TVA: fără repaus, un domeniu propriu, restaurare la orice secundă din ultimele 14 zile
([prețuri](https://figala.dev/pricing.md)).

## Implementare (deployment)

- **Din folderul dumneavoastră:** `npx figala deploy`. CLI împachetează folderul fără `.env*`, `.git` și pachetele instalate, îi face build-ul și
  așteaptă până când aplicația este online. Fără un cont, o implementează oricum și afișează un link pentru revendicarea aplicației.
- **Din GitHub:** conectați repository-ul (`figala git connect owner/name` sau `connect_git`); fiecare push pe branch
  declanșează o implementare, iar cu planul Pro fiecare pull request primește o previzualizare cu adresă proprie.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy sveltekit --repo my-app`.

Figala face build-ul cu Railpack: acesta detectează npm, pnpm, yarn sau bun din fișierul lockfile, versiunea Node din `engines.node`
și rulează `install` și `build` din `package.json`.

## Configurare

Acest `figala.toml` din rădăcina repository-ului este cel folosit de șablon:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node build"
health = "/health"
```

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, traficul nu este comutat către noua versiune.
## SvelteKit pe Figala

- **Adaptorul:** `npm i -D @sveltejs/adapter-node`, apoi transmiteți-l pluginului în `vite.config.ts` (SvelteKit 3; în
  SvelteKit 2 se pune în `svelte.config.js`):

  ```ts
  import adapter from "@sveltejs/adapter-node";
  import { sveltekit } from "@sveltejs/kit/vite";
  import { defineConfig } from "vite";

  export default defineConfig({ plugins: [sveltekit({ adapter: adapter() })] });
  ```

  `adapter-auto` nu produce un server pentru Figala, așa că build-ul se încheie fără să existe ceva de pornit.
- **Portul și adresa:** serverul rezultat din build citește `PORT` și ascultă implicit pe `0.0.0.0`; nu este nimic de setat.
- **Acțiunile de formular:** adapter-node preia adresa din headerul `host` și presupune `https`, ceea ce este corect în spatele proxy-ului
  Figala. Dacă vedeți „Cross-site POST form submissions are forbidden”, setați `ORIGIN` la adresa completă a aplicației.
- **Calea pentru verificarea de stare:** o rută care răspunde cu 200, de exemplu `src/routes/health/+server.ts` cu
  `export const GET = () => new Response("ok");`.
- **O bază de date:** adăugați `[databases.db]` cu `engine = "postgres"`, setați `DATABASE_URL = "${{db.DATABASE_URL}}"` sub
  `[services.web.env]` și citiți-o pe server. Migrările se pun în `predeploy`.
- **Un site static** (adapter-static) nu are nevoie de server: implementați-l ca [serviciu static](../figala-toml.md).

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică
  resursele proiectului. Mai multe: [Variabile și secrete](../variables.md).
- O variabilă nouă este un secret (mascat, nu mai este afișat niciodată), cu excepția cazului în care numele ei are un prefix public.
- Variabilele `PUBLIC_` sunt transmise și build-ului, așa că modificarea uneia necesită un nou build (rezultatul precizează acest lucru).

## Cât durează

Șablonul a ajuns online dintr-un folder în mai puțin de 5 minute la un build la rece (287 de secunde, 2026-11-19); build-urile ulterioare refolosesc cache-ul.

## Când eșuează

- `figala deploy --json` returnează cauza și o soluție; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: adaptorul este în continuare `adapter-auto`, comanda `start` lipsește sau calea pentru verificarea de stare nu există.
- Loguri: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
- Valorile în care trebuie să se încadreze fiecare aplicație (dimensiunea cererilor, memoria pentru build, sandbox-ul): [Limite](../limits.md).
