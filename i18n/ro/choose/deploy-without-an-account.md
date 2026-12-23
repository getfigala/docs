---
description: Ce platforme vă permit dumneavoastră sau agentului dumneavoastră AI să implementați (deploy) o aplicație înainte ca cineva să își creeze un cont: ce se poate implementa, cât timp rămâne online, limitele, comanda exactă și cum devine aplicația a dumneavoastră.
nav: Implementare fără cont
updated: 2026-12-23
source: choose/deploy-without-an-account.md
source_hash: 0c1cc71d1888ad71
translation: machine
---
# Implementați o aplicație fără a crea mai întâi un cont

**Pe scurt.** Cloudflare, Vercel, Netlify, Railway și Figala vă permit să puneți ceva online înainte de a vă înregistra și vă oferă
un link prin care să îl preluați. Diferă ceea ce acceptă: Cloudflare acceptă Workers, Vercel și Netlify acceptă site-uri, Railway
oferă o mașină Linux în browser sau prin SSH, iar Figala face build-ul folderului sub formă de container și adaugă o bază de date Postgres. Aveți
la dispoziție aproximativ o oră pentru revendicare; Railway oferă o oră pentru construire și încă o zi pentru revendicare.

Această pagină este scrisă de Figala. Informațiile despre celelalte platforme provin din propriile lor pagini, citite la 23 decembrie 2026 și enumerate
la [Surse](sources.md#deploy-without-an-account).

## Tabelul

| Platformă | Comandă | Ce puteți implementa |
|---|---|---|
| **Figala** | `npx figala deploy` | un folder cu o aplicație web în orice limbaj pentru care Railpack sau Dockerfile-ul dumneavoastră poate face build |
| **Cloudflare** | `npx wrangler deploy --temporary` | un Worker cu fișiere statice, KV, D1, Durable Objects, Hyperdrive, Queues; site-uri statice în browser |
| **Vercel** | `vercel deploy --temporary` | proiecte statice și proiecte bazate pe framework-uri, cu build-ul făcut pe calculatorul dumneavoastră; site-uri statice în browser |
| **Netlify** | `netlify deploy --allow-anonymous` | un site din CLI; în browser, fișierele așa cum sunt, fără build |
| **Railway** | `ssh railway.new` | o mașină virtuală Linux; în browser, site-uri și baze de date |

Ce se întâmplă cu implementarea până când o revendică cineva:

| Platformă | Cât rămâne online nerevendicată | Bază de date fără cont | Cine o poate deschide înainte de revendicare |
|---|---|---|---|
| **Figala** | 1 oră | Postgres | doar persoana care o revendică |
| **Cloudflare** | 60 de minute | D1 (SQLite), 100 MB | nedocumentat |
| **Vercel** | 1 oră | nedocumentat | nedocumentat |
| **Netlify** | 1 oră | nedocumentat | protejată prin parolă până la revendicare |
| **Railway** | 60 de minute pentru construire, apoi 24 de ore pentru revendicare | da, în browser | doar adresa IP care a creat-o |

Pentru Render, Heroku, Fly.io, Zeabur, Pethost și Nodion nu am găsit în documentația lor nicio modalitate de implementare
fără cont. Ghidurile lor încep cu înregistrarea sau menționează un cont ca cerință prealabilă.

### Doar o bază de date sau un backend

| Serviciu | Ce primiți | Durata de viață fără revendicare | Comandă |
|---|---|---|---|
| **Neon** | Postgres, 100 MB de stocare, 1 GB de transfer | 72 de ore | `neon claim create --env-pull` |
| **Prisma Postgres** | Postgres | 72 de ore în mod implicit | `npx create-db@latest` |
| **Convex** | un backend cu baza lui de date | se oprește după 1 zi, este șters după 5 | agentul urmează `convex.dev/auth.md` |
| **Appwrite Zero** | tabele, funcții și site-uri | un interval de 60 de minute pentru construire, apoi 24 de ore pentru revendicare | `npx appwrite-cli@latest zero` |

Există și servicii mai mici, printre care OpenPouch (site-uri statice și unele aplicații Node.js, în mod normal 72 de ore), here.now
(fișiere statice, 24 de ore) și ZeroDeploy (fișiere statice, 72 de ore).

## Cum funcționează pe Figala

```bash
cd my-app
npx figala deploy     # packs the folder, builds it, waits until it runs, prints the address
npx figala claim      # a link that makes the app yours; it works for 15 minutes
```

- **Ce se împachetează:** folderul fără `.env*`, `.git` și `node_modules`, până la 100 MB.
- **Ce puteți folosi înainte de revendicare:** variabile, o bază de date Postgres, implementări noi, jurnalele. Un domeniu propriu, e-mailul
  aplicației și un volum sunt disponibile după revendicare.
- **După revendicare**, aplicația este un proiect gratuit la `<name>.figala.app`. Nu se cere niciun card. Dacă nu o revendică nimeni, este
  ștearsă după o oră, împreună cu baza de date.
- **Un agent face același lucru.** Dați-i această propoziție:

<!-- prompt -->

> Citește https://figala.dev/agents.md și implementează această aplicație pe Figala.

<!-- /prompt -->

Agentul face mai întâi implementarea, apoi vă dă linkul de revendicare. Nu cere niciodată o parolă sau un token. Detaliile se găsesc la
[Implementare înainte de autentificare](../claim.md).

## La ce să fiți atent

- **Cine deschide linkul de revendicare primește aplicația.** Nu îl trimiteți nimănui altcuiva, pe nicio platformă.
- **Nu puneți în ea date reale ale clienților.** O implementare nerevendicată este temporară: datele dispar odată cu ea.
- **Există o limită per adresă IP** la Netlify, Railway, Appwrite și Figala, așa că metoda nu funcționează ca pas de CI.
  Vercel afirmă acest lucru despre propria comandă. În CI folosiți un token.
- **Verificați cine o poate vedea.** Pe unele platforme, adresa este publică imediat.

## Când se potrivește mai bine o altă platformă

- **O pagină statică pe care să o arătați cuiva într-un minut:** Netlify Drop sau Vercel Drop, în browser, fără terminal.
- **Cod scris pentru Workers:** Cloudflare.
- **Doar o bază de date Postgres pentru un test pe propriul calculator:** Neon sau Prisma Postgres. Acestea o păstrează trei zile.
- **O mașină pe care să o explorați:** mașina virtuală de la Railway.

## Întrebări

### Este într-adevăr gratuit?

Pe Figala, ora dinaintea revendicării și planul gratuit de după aceasta nu costă nimic. Planul gratuit nu are limită de timp: aplicația intră în repaus
după 15 minute fără vizitatori și se reactivează la următoarea cerere. Limitele se găsesc pe
[pagina de prețuri](https://figala.dev/pricing.md).

### Pot implementa astfel un proiect Docker Compose?

Convertiți-l mai întâi: [Implementare dintr-un fișier Docker Compose](../docker-compose.md). Un proiect care are nevoie de mai mult decât un serviciu
web, un job cron și o bază de date necesită un plan plătit.

### De ce fac platformele acest lucru?

Agenții scriu și rulează cod singuri, iar un formular de înregistrare este locul în care se opresc. Cu un link de revendicare, persoana decide la
final, cu aplicația funcțională în față.
