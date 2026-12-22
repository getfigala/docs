---
description: "Implementați un server Nitro pe Figala: figala.toml testat, o bază de date, variabile, limite și ce trebuie făcut când implementarea eșuează."
updated: 2026-12-05
source: frameworks/nitro.md
source_hash: 9d6ae6078c949351
translation: machine
---
# Implementați Nitro pe Figala

Figala rulează aplicația dumneavoastră Nitro ca server în UE, cu o bază de date PostgreSQL opțională, domenii
proprii și e-mail. Acest ghid a fost verificat cu Nitro 2.13 la 2026-11-19.

## Implementare

- **Din folderul dumneavoastră:** `npx figala deploy` (CLI împachetează folderul fără `.env*`, `.git` și `node_modules`, face build-ul
  și așteaptă până când aplicația este online). Fără cont, implementează oricum aplicația și afișează un link de revendicare.
- **Din GitHub:** conectați repository-ul (`figala git connect owner/name` sau `connect_git`); fiecare push pe branch
  declanșează o implementare, iar cu planul Pro fiecare pull request primește o previzualizare cu propria adresă.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy nitro --repo my-app`.

Figala face build-ul cu Railpack: detectează npm, pnpm, yarn sau bun din lockfile, versiunea Node din `engines.node`
și rulează `install`, `build` și `start` din `package.json`. Aplicația trebuie să asculte pe portul din variabila `PORT`.

## Configurare

Un fișier `figala.toml` opțional în rădăcina repository-ului descrie serviciile, baza de date și variabilele. Cel
de mai jos este configurația testată a șablonului:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "node .output/server/index.mjs"
health = "/health"

[services.web.env]
HOST = "0.0.0.0"
```

Fără un preset, Nitro face build pentru `node-server`; serverul este `.output/server/index.mjs`. Acesta citește `PORT` și ascultă pe toate interfețele; `HOST` este opțional (măsurat la 2026-11-19).

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, niciun trafic nu este comutat pe noua versiune.

## Nitro pe Figala

- **Nu este necesar un preset Figala:** ieșirea implicită `node-server` este ceea ce rulează Figala.
- **Stocare:** `useStorage()` din Nitro cu driverul implicit de memorie funcționează per instanță, iar datele se pierd la repornire. Pentru datele care
  trebuie să persiste, folosiți baza de date a proiectului (`DATABASE_URL`), stocarea de fișiere (`[buckets.<name>]` în `figala.toml`, variabilele `S3_*`)
  sau un serviciu Valkey.
- **Sarcini programate:** preferați un serviciu cron Figala (`type = "cron"`, `schedule`, `command`) în locul planificatorului
  din proces al Nitro atunci când rulează mai mult de o instanță (pe Business, un serviciu web rulează implicit 2 instanțe).

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică
  resursele proiectului.
- O variabilă nouă este un secret (mascat, nu mai este afișat niciodată), cu excepția cazului în care numele ei are un prefix public (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); variabilele cu prefix public sunt disponibile și în timpul build-ului, așa că modificarea uneia
  necesită un nou build (rezultatul indică acest lucru).

## Limite

- **Cereri:** corpul unei cereri are cel mult 100 MB, iar răspunsul trebuie să înceapă în 125 de secunde (edge-ul din fața
  Figala). Pentru operațiunile lungi, transmiteți răspunsul în flux (streaming) sau rulați-le ca job (`figala job run`).
- **Build:** fiecare build primește 2 vCPU și 2 GiB de memorie. Un build foarte mare (un bundle de administrare mare, un monorepo) poate rămâne fără resurse;
  eroarea indică `build.oom`. Faceți build-ul mai ușor sau împărțiți-l.
- **Sandbox:** aplicațiile rulează sub gVisor. ICMP brut (ping) și Docker în interiorul aplicației nu sunt disponibile.
- **Memorie:** memoria planului este partajată de serviciile unui proiect (planul gratuit: 512 MB pentru o aplicație). Setați dimensiunea unui serviciu în
  `figala.toml` (`size = "1gb"`).

## Cât durează

Șablonul a ajuns online dintr-un folder în aproximativ 4,5 minute, la un build la rece (11-19).

## Când eșuează

- `figala deploy --json` returnează cauza și o soluție; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: aplicația ascultă pe `localhost` în loc de `0.0.0.0`, scriptul `start` lipsește,
  calea pentru verificarea de stare nu există sau lipsește o variabilă necesară în timpul build-ului.
- Loguri: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
