---
description: Implementați o aplicație React Router (modul framework) pe Figala: fișierul figala.toml testat, o bază de date, variabile, limite și ce trebuie făcut când eșuează.
updated: 2026-11-19
source: frameworks/react-router.md
source_hash: 80202c7fa62a1194
translation: machine
---
# Implementați React Router (modul framework) pe Figala

Figala rulează aplicația dumneavoastră React Router ca server în UE, cu o bază de date PostgreSQL opțională, domenii proprii
și e-mail. Acest ghid a fost verificat cu React Router 8.5 la 2026-11-19.

## Implementare

- **Din folderul dumneavoastră:** `npx figala deploy` (CLI-ul împachetează folderul fără `.env*`, `.git` și `node_modules`, face build-ul
  și așteaptă până când aplicația este online). Fără cont, aplicația este implementată oricum și se afișează un link de revendicare pentru ea.
- **Din GitHub:** conectați depozitul (`figala git connect owner/name` sau `connect_git`); fiecare push pe branch
  declanșează o implementare, iar cu planul Pro fiecare pull request primește o previzualizare cu propria adresă.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy react-router --repo my-app`.

Figala face build-ul cu Railpack: detectează npm, pnpm, yarn sau bun din lockfile, versiunea Node din `engines.node`
și rulează `install`, `build` și `start` din `package.json`. Aplicația trebuie să asculte pe portul din variabila `PORT`.

## Configurare

Un fișier `figala.toml` opțional în rădăcina depozitului descrie serviciile, baza de date și variabilele. Cel
de mai jos este configurația testată a șablonului:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "npm run start"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

`react-router-serve ./build/server/index.js` (scriptul `start` implicit) servește rutele randate pe server și resursele pentru client; citește `PORT` și `HOST`.

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, niciun trafic nu este comutat către noua versiune.

## React Router pe Figala

- **Randare pe server:** păstrați `ssr: true` în `react-router.config.ts`; loaderele și acțiunile rulează pe Figala.
- **O rută de verificare a stării:** o rută de resurse fără interfață (`app/routes/health.ts`, care exportă un `loader` ce returnează JSON) este o
  verificare de stare bună; adăugați-o în `app/routes.ts`.
- **O bază de date:** adăugați `[databases.db]` și citiți `process.env.DATABASE_URL` în loadere și acțiuni (module exclusiv de server).

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică
  resursele proiectului.
- O variabilă nouă este un secret (mascat, nu mai este afișat niciodată), cu excepția cazului în care numele său are un prefix public (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); variabilele cu prefix public sunt disponibile și în timpul build-ului, așa că modificarea uneia
  necesită un nou build (rezultatul indică acest lucru).

## Limite

- **Cereri:** corpul unei cereri are cel mult 100 MB, iar răspunsul trebuie să înceapă în cel mult 125 de secunde (edge-ul din fața platformei
  Figala). Pentru operațiunile de durată folosiți streaming sau rulați-le ca job unic (`figala job run`).
- **Build:** fiecare build primește 2 vCPU și 2 GiB de memorie. Un build foarte mare (un bundle mare de administrare, un monorepo) poate rămâne fără memorie;
  eșecul indică `build.oom`. Faceți build-ul mai ușor sau împărțiți-l.
- **Sandbox:** aplicațiile rulează sub gVisor. ICMP brut (ping) și Docker în interiorul aplicației nu sunt disponibile.
- **Memorie:** memoria planului este partajată de serviciile unui proiect (planul gratuit: 512 MB pentru o aplicație). Setați dimensiunea unui serviciu în
  `figala.toml` (`size = "1gb"`).

## Cât durează

Șablonul a ajuns online dintr-un folder în aproximativ 4 minute, cu un build la rece (11-19).

## Când eșuează

- `figala deploy --json` returnează cauza și o soluție; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: aplicația ascultă pe `localhost` în loc de `0.0.0.0`, scriptul `start` lipsește, calea
  verificării de stare nu există sau lipsește o variabilă necesară în timpul build-ului.
- Loguri: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
