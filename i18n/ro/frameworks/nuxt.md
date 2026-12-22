---
description: Implementați o aplicație Nuxt pe Figala: figala.toml testat, configurația de runtime, o bază de date, variabilele, limitele și ce trebuie făcut când eșuează.
updated: 2026-11-19
source: frameworks/nuxt.md
source_hash: 0cd52bb516d9be9c
translation: machine
---
# Implementați Nuxt pe Figala

Figala rulează aplicația dumneavoastră Nuxt ca server în UE, cu o bază de date PostgreSQL opțională, domenii
proprii și e-mail. Acest ghid a fost verificat cu Nuxt 4.6 la data de 2026-11-19.

## Implementare

- **Din folderul dumneavoastră:** `npx figala deploy` (CLI-ul împachetează folderul fără `.env*`, `.git` și `node_modules`, face build-ul
  și așteaptă până când aplicația este online). Fără cont, implementează oricum și afișează un link de revendicare pentru aplicație.
- **Din GitHub:** conectați repository-ul (`figala git connect owner/name` sau `connect_git`); fiecare push pe branch
  este implementat, iar cu planul Pro fiecare pull request primește o previzualizare cu propria adresă.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy nuxt --repo my-app`.

Figala face build-ul cu Railpack: detectează npm, pnpm, yarn sau bun din lockfile, versiunea Node din `engines.node`
și rulează `install`, `build` și `start` din `package.json`. Aplicația trebuie să asculte pe portul din variabila `PORT`.

## Configurare

Un fișier opțional `figala.toml` în rădăcina repository-ului descrie serviciile, baza de date și variabilele. Cea
de mai jos este configurația testată a șablonului:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/api/health"

[services.web.env]
HOST = "0.0.0.0"
```

Nuxt face build-ul cu preset-ul implicit `node-server` al Nitro; serverul este `.output/server/index.mjs`. Acesta citește `PORT` și ascultă pe toate interfețele; `HOST` este opțional (o aplicație Nuxt fără această variabilă a ajuns online pe 2026-11-19, șablonul o setează totuși).

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, niciun trafic nu este comutat către noua versiune.

## Nuxt pe Figala

- **Configurația de runtime:** valorile `runtimeConfig` pot fi suprascrise la runtime cu variabile `NUXT_*`
  (`NUXT_API_SECRET`, `NUXT_PUBLIC_API_BASE`); o variabilă `NUXT_PUBLIC_` este transmisă și build-ului.
- **O bază de date:** adăugați `[databases.db]` (`engine = "postgres"`) și citiți `process.env.DATABASE_URL` în rutele de server
  (`server/api/*`), de exemplu cu Drizzle; migrările se pun în `predeploy`.
- **Scriptul `postinstall`** (`nuxt prepare`) rulează în timpul build-ului, ca de obicei.

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică
  resursele proiectului.
- O variabilă nouă este un secret (mascat, nu mai este afișat niciodată), cu excepția cazului în care numele ei are un prefix public (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); variabilele cu prefix public sunt disponibile și la build, așa că modificarea uneia
  necesită un nou build (rezultatul indică acest lucru).

## Limite

- **Cereri:** corpul unei cereri are cel mult 100 MB, iar răspunsul trebuie să înceapă în 125 de secunde (edge-ul din fața
  Figala). Pentru lucrările lungi folosiți streaming sau rulați-le ca job (`figala job run`).
- **Build:** fiecare build primește 2 vCPU și 2 GiB de memorie. Un build foarte mare (un bundle de administrare mare, un monorepo) poate epuiza resursele;
  eșecul indică `build.oom`. Faceți build-ul mai ușor sau împărțiți-l.
- **Sandbox:** aplicațiile rulează sub gVisor. ICMP brut (ping) și Docker în interiorul aplicației nu sunt disponibile.
- **Memorie:** memoria planului este partajată de serviciile unui proiect (planul gratuit: 512 MB pentru o aplicație). Setați dimensiunea unui serviciu în
  `figala.toml` (`size = "1gb"`).

## Cât durează

Șablonul a ajuns online dintr-un folder în aproximativ 5.5 minute, la un build la rece (11-19).

## Când eșuează

- `figala deploy --json` returnează cauza și o soluție; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: aplicația ascultă pe `localhost` în loc de `0.0.0.0`, lipsește scriptul `start`, calea pentru
  verificarea de stare nu există sau lipsește o variabilă necesară la build.
- Loguri: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
