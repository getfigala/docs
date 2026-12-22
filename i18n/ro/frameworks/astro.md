---
description: Implementați un site Astro cu randare pe server pe Figala: adaptorul Node, HOST, fișierul figala.toml testat, limitele și ce trebuie făcut când implementarea eșuează.
updated: 2026-11-19
source: frameworks/astro.md
source_hash: 04de028bef5d38cf
translation: machine
---
# Implementați Astro (randare pe server) pe Figala

Figala rulează aplicația dumneavoastră Astro ca server în UE, cu o bază de date PostgreSQL opțională, domenii proprii
și e-mail. Acest ghid a fost verificat cu Astro 7.4 la 2026-11-19.

## Implementare

- **Din folderul dumneavoastră:** `npx figala deploy` (CLI împachetează folderul fără `.env*`, `.git` și `node_modules`, face build-ul
  și așteaptă până când aplicația este online). Fără cont, implementarea are loc oricum, iar CLI afișează un link de revendicare a aplicației.
- **Din GitHub:** conectați repository-ul (`figala git connect owner/name` sau `connect_git`); fiecare push pe branch
  declanșează o implementare, iar cu planul Pro fiecare pull request primește o previzualizare cu propria adresă.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy astro --repo my-app`.

Figala face build-ul cu Railpack: detectează npm, pnpm, yarn sau bun din lockfile, versiunea Node din `engines.node`
și rulează `install`, `build` și `start` din `package.json`. Aplicația trebuie să asculte pe portul din variabila `PORT`.

## Configurare

Un fișier opțional `figala.toml` în rădăcina repository-ului descrie serviciile, baza de date și variabilele. Cea
de mai jos este configurația testată a șablonului:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node ./dist/server/entry.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Cu `output: 'server'` și `@astrojs/node` în modul `standalone`, serverul este `dist/server/entry.mjs`; acesta citește `PORT` și `HOST`. Setați `HOST = "0.0.0.0"` (altfel serverul standalone ascultă pe host-ul din `astro.config.mjs`, care implicit nu este accesibil din afara containerului).

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, niciun trafic nu este comutat către noua versiune.

## Astro pe Figala

- **Adaptorul:** `@astrojs/node` cu `mode: 'standalone'` (consultați `astro.config.mjs`); acest ghid acoperă randarea
  pe server.
- **Variabile:** variabilele `PUBLIC_` sunt transmise build-ului; celelalte sunt citite la rulare, pe server
  (`import.meta.env` / `process.env` în codul de server).
- **O bază de date:** adăugați `[databases.db]` și citiți `process.env.DATABASE_URL` în endpoint-urile de server și în server islands.

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică
  resursele proiectului.
- O variabilă nouă este un secret (mascată, nu mai este afișată niciodată), cu excepția cazului în care numele ei are un prefix public (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); variabilele cu prefix public sunt disponibile și în timpul build-ului, așa că modificarea uneia
  necesită un nou build (rezultatul indică acest lucru).

## Limite

- **Cereri:** corpul unei cereri are cel mult 100 MB, iar răspunsul trebuie să înceapă în cel mult 125 de secunde (edge-ul din fața
  Figala). Pentru lucrările de durată, transmiteți răspunsul în flux (streaming) sau rulați-le ca job (`figala job run`).
- **Build:** fiecare build primește 2 vCPU și 2 GiB de memorie. Un build foarte mare (un bundle mare de administrare, un monorepo) poate rămâne fără memorie;
  eșecul este raportat ca `build.oom`. Faceți build-ul mai ușor sau împărțiți-l.
- **Sandbox:** aplicațiile rulează sub gVisor. ICMP brut (ping) și Docker în interiorul aplicației nu sunt disponibile.
- **Memorie:** memoria planului este partajată între serviciile unui proiect (planul gratuit: 512 MB pentru o aplicație). Setați dimensiunea unui serviciu în
  `figala.toml` (`size = "1gb"`).

## Cât durează

Șablonul a ajuns online dintr-un folder în aproximativ 4,5 minute, cu un build la rece (11-19).

## Când eșuează

- `figala deploy --json` returnează cauza și o soluție; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: aplicația ascultă pe `localhost` în loc de `0.0.0.0`, scriptul `start` lipsește, calea
  verificării de stare nu există sau lipsește o variabilă necesară la build.
- Jurnale: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
