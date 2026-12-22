---
description: Implementați o aplicație Next.js pe Figala cu PostgreSQL și Drizzle: figala.toml testat, migrările, variabilele, limitele și ce faceți când eșuează.
updated: 2026-12-05
source: frameworks/nextjs.md
source_hash: daec8086c80299d6
translation: machine
---
# Implementați Next.js pe Figala

Figala rulează aplicația dumneavoastră Next.js ca server în UE, cu o bază de date PostgreSQL opțională, domenii
proprii și e-mail. Acest ghid a fost verificat cu Next.js 16.4 pe 2026-11-19.

## Implementare

- **Din folderul dumneavoastră:** `npx figala deploy` (CLI-ul împachetează folderul fără `.env*`, `.git` și `node_modules`, face build-ul
  și așteaptă până când aplicația este online). Fără cont, implementează oricum și afișează un link de revendicare a aplicației.
- **Din GitHub:** conectați repository-ul (`figala git connect owner/name` sau `connect_git`); fiecare push în branch
  declanșează o implementare, iar cu planul Pro fiecare pull request primește o previzualizare cu propria adresă.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy nextjs --repo my-app` creează repository-ul dumneavoastră din șablonul Next.js + Drizzle.

Figala face build-ul cu Railpack: detectează npm, pnpm, yarn sau bun din lockfile, versiunea Node din `engines.node`
și rulează `install`, `build` și `start` din `package.json`. Aplicația trebuie să asculte pe portul din variabila `PORT`.

## Configurare

Un fișier `figala.toml` opțional în rădăcina repository-ului descrie serviciile, baza de date și variabilele. Cel
de mai jos este configurația testată a șablonului:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
health = "/api/health"
predeploy = "npm run db:migrate"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

`next start` (scriptul `start` implicit) ascultă pe `PORT`; nu este necesar `output: "standalone"`.

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, traficul nu este comutat pe noua versiune.

## Next.js pe Figala

- **Server Actions și implementări:** Figala setează `NEXT_SERVER_ACTIONS_ENCRYPTION_KEY` o singură dată per serviciu (aceeași în
  fiecare build) și `NEXT_DEPLOYMENT_ID` pentru fiecare build, astfel încât Server Actions continuă să funcționeze între implementări și instanțe.
- **Randare dinamică:** Next.js 16 randează static în mod implicit. O pagină care citește baza de date la momentul cererii trebuie
  să opteze explicit pentru aceasta, de exemplu cu `await connection()` din `next/server` înainte de interogare; altfel, build-ul citește
  baza de date o singură dată.
- **Imagini:** `next/image` optimizează pe server (cu sharp); imaginile optimizate se contabilizează în memoria și
  stocarea temporară a aplicației.
- **ISR cu mai multe instanțe:** cache-ul implicit este per instanță. Cu `replicas > 1` (în planul Business valoarea implicită
  este 2), folosiți un cache partajat (un serviciu Valkey și un handler de cache) sau setați `replicas = 1`.
- **Migrări:** puneți-le în `predeploy` (`npm run db:migrate` cu Drizzle, `npx prisma migrate deploy` cu Prisma):
  rulează o singură dată per implementare, cu noua imagine, înainte de comutarea traficului; dacă eșuează, versiunea veche continuă
  să servească cererile.

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică resursele
  proiectului.
- O variabilă nouă este un secret (mascat, nu mai este afișat niciodată), cu excepția cazului în care numele ei are un prefix public (`NEXT_PUBLIC_`,
  `NUXT_PUBLIC_`, `VITE_`, `PUBLIC_`, …); variabilele cu prefix public sunt disponibile și în timpul build-ului, așa că modificarea uneia
  necesită un nou build (rezultatul indică acest lucru).

## Limite

- **Cereri:** corpul unei cereri are cel mult 100 MB, iar răspunsul trebuie să înceapă în 125 de secunde (edge-ul din fața
  Figala). Transmiteți prin streaming operațiunile lungi sau rulați-le ca job (`figala job run`).
- **Build:** fiecare build primește 2 vCPU și 2 GiB de memorie. Un build foarte mare (un bundle de administrare mare, un monorepo) poate rămâne fără memorie;
  eroarea indică `build.oom`. Reduceți build-ul sau împărțiți-l.
- **Sandbox:** aplicațiile rulează sub gVisor. ICMP brut (ping) și Docker în interiorul aplicației nu sunt disponibile.
- **Memorie:** memoria planului este partajată de serviciile unui proiect (planul gratuit: 512 MB pentru o aplicație). Setați dimensiunea unui serviciu în
  `figala.toml` (`size = "1gb"`).

## Cât durează

Șablonul (Next.js 16 + Drizzle + PostgreSQL) a ajuns online dintr-un folder în 6 minute la un build la rece (11-19); build-urile ulterioare reutilizează cache-ul.

## Când eșuează

- `figala deploy --json` returnează cauza și o soluție; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: aplicația ascultă pe `localhost` în loc de `0.0.0.0`, scriptul `start` lipsește, calea
  verificării de stare nu există sau lipsește o variabilă necesară în timpul build-ului.
- Loguri: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
