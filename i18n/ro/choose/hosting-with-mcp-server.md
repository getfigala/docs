---
description: Șaptesprezece platforme de găzduire cu un server MCP oficial, comparate după ce poate face un agent cu acesta: implementarea unui folder local, citirea jurnalelor, revenirea la o versiune anterioară, crearea unei baze de date Postgres și restaurarea ei la un moment dat.
nav: Găzduire cu un server MCP
updated: 2026-12-23
source: choose/hosting-with-mcp-server.md
source_hash: ece929726d875520
translation: machine
---
# Găzduirea aplicațiilor cu un server MCP care implementează, citește jurnale și revine la versiuni anterioare

**Răspuns scurt.** Aproape fiecare platformă de aplicații are acum un server MCP oficial, astfel încât un agent precum Claude Code, Cursor sau
Codex poate implementa (deploy) pe majoritatea dintre ele. Diferențele apar atunci când ceva nu merge bine. Pentru revenirea la o versiune
anterioară am găsit un instrument documentat la Vercel, Pethost și Figala. Pentru restaurarea unei baze de date Postgres la un moment dat am
găsit unul la Railway, Fly.io, Sliplane și Figala. Dacă proiectul dumneavoastră este un folder fără repository Git, luați în considerare Netlify,
Railway, Heroku, Koyeb, Pethost, Hostim.dev sau Figala.

Această pagină este scrisă de Figala. Informațiile despre celelalte platforme provin din documentația, repository-urile și pachetele publicate
ale acestora, citite la 23 decembrie 2026 și enumerate la [Surse](sources.md#hosting-with-an-mcp-server).

## Comparația

**Da** înseamnă că există un instrument sau o declarație a furnizorului în acest sens. **Parțial** înseamnă că funcționează cu o restricție, explicată
sub tabele. **Nedocumentat** înseamnă că nu am găsit nicio declarație, nici într-un sens, nici în celălalt: este posibil să funcționeze totuși.

### Implementare, jurnale și revenire

| Platformă | Implementează un folder local | Jurnale de rulare și de build | Revine la o versiune anterioară |
|---|---|---|---|
| **Figala** | da, serverul local | ambele | da, `rollback` |
| **Vercel** | parțial: conținutul fișierelor, până la 300 de fișiere și 4 MiB | ambele | da, `request_rollback` |
| **Netlify** | da | jurnale de cereri | nedocumentat |
| **Render** | nedocumentat | ambele | nedocumentat |
| **Railway** | da, serverul local | ambele | nedocumentat |
| **Fly.io** | nedocumentat | ambele | parțial: implementarea unui commit sau a unei imagini anterioare |
| **Heroku** | da, serverul local | de rulare | nedocumentat |
| **Cloudflare** | nedocumentat | ambele | da pentru Pages, printr-un instrument general |
| **DigitalOcean** | nedocumentat | ambele | nedocumentat |
| **Northflank** | nedocumentat | da, `diagnose` | nedocumentat |
| **Koyeb** | da | ambele | nedocumentat |
| **Zeabur** | nedocumentat | ambele | nedocumentat |
| **Sliplane** | nedocumentat | de rulare | parțial: implementarea unui tag de imagine anterior |
| **Clever Cloud** | nu | de rulare | parțial: implementarea unui commit anterior |
| **Pethost** | da | ambele | da, `DeployProject` cu o implementare anterioară |
| **Nodion** | parțial: un push către remote-ul său Git | da | nedocumentat |
| **Hostim.dev** | da | ambele | nedocumentat |

### Bază de date și domeniu

| Platformă | Creează Postgres | Restaurează Postgres la un moment dat | Adaugă un domeniu propriu |
|---|---|---|---|
| **Figala** | da | da, într-o bază de date nouă | da |
| **Vercel** | nedocumentat | nedocumentat | da |
| **Netlify** | parțial: doar instrucțiuni | nedocumentat | nedocumentat |
| **Render** | da | nedocumentat | nedocumentat |
| **Railway** | da | da, în planul Pro, dacă a fost activată în prealabil | da, serverul local |
| **Fly.io** | da | da, într-un cluster nou | nu, certificatele pot fi doar citite |
| **Heroku** | parțial: un instrument general pentru suplimente | nedocumentat | nedocumentat |
| **Cloudflare** | nedocumentat (D1 este SQLite) | nedocumentat pentru Postgres | da |
| **DigitalOcean** | da | nedocumentat | da |
| **Northflank** | da | nedocumentat | nedocumentat |
| **Koyeb** | nedocumentat | nedocumentat | nedocumentat |
| **Zeabur** | parțial: dintr-un șablon | nedocumentat | da |
| **Sliplane** | da | da, într-o bază de date nouă | da |
| **Clever Cloud** | da, printr-un instrument general | nedocumentat | da, printr-un instrument general |
| **Pethost** | da | nedocumentat; restaurează snapshot-uri | da |
| **Nodion** | da | nedocumentat | nedocumentat |
| **Hostim.dev** | da | nu | da |

### Adrese

| Platformă | Adresa serverului sau comanda |
|---|---|
| **Figala** | `https://mcp.figala.dev/mcp` sau `figala mcp` pe computerul dumneavoastră |
| **Vercel** | `https://mcp.vercel.com` |
| **Netlify** | `https://mcp.netlify.com/mcp` sau `npx -y @netlify/mcp` |
| **Render** | `https://mcp.render.com/mcp` |
| **Railway** | `https://mcp.railway.com` sau `railway mcp local` |
| **Fly.io** | `https://mcp.fly.io` |
| **Heroku** | `https://mcp.heroku.com/mcp` sau `heroku mcp:start` |
| **Cloudflare** | `https://mcp.cloudflare.com/mcp` |
| **DigitalOcean** | `https://mcp.digitalocean.com/mcp` |
| **Northflank** | `https://mcp.northflank.com/mcp` |
| **Koyeb** | `npx -y @koyeb/mcp-server` |
| **Zeabur** | `npx @zeabur/mcp-server` |
| **Sliplane** | `https://mcp.sliplane.io` |
| **Clever Cloud** | se instalează din repository-ul său |
| **Pethost** | `https://mcp.pethost.dev/mcp` |
| **Nodion** | `https://mcp.nodion.net/mcp` |
| **Hostim.dev** | `hostim mcp` |

Pentru Scalingo nu am găsit niciun server MCP oficial în documentația sa sau în organizația sa GitHub.

O listă de instrumente nu reprezintă întreaga platformă. Render, de exemplu, oferă rollback și recuperare la un moment dat în panoul său de control;
tabelele arată doar ce fac instrumentele MCP documentate. Railway are două servere cu instrumente diferite. Cloudflare, Clever Cloud
și Northflank au și un instrument general, care poate accesa o parte mai mare din API-ul lor decât instrumentele cu nume propriu.

## Ce trebuie să verificați înainte de a lăsa un agent să implementeze

1. **Vă vede fișierele?** Un server la distanță nu poate citi computerul dumneavoastră. Fie proiectul se află într-un repository Git, fie
   aveți nevoie de un server local sau de un CLI.
2. **Poate citi de ce a eșuat o implementare?** Fără jurnalul de build și jurnalul de rulare, agentul ghicește.
3. **Poate anula?** Căutați un rollback al aplicației și o restaurare a bazei de date. Sunt două lucruri diferite: revenirea
   la versiunea anterioară nu readuce rândurile șterse.
4. **Cine confirmă un pas distructiv?** Agentul ar trebui să vă întrebe înainte de un rollback, de o restaurare sau de o ștergere.
5. **Cine poate cheltui?** În cazul facturării în funcție de consum, un agent care adaugă servicii sau implementează în buclă vă modifică factura.
6. **Ajung secretele la model?** Tot ce returnează un instrument intră în contextul modelului.

## Cum funcționează pe Figala

Instrumentele sunt aceleași pe ambele servere; [referința MCP](../mcp.md) le enumeră pe toate, împreună cu parametrii lor.

| Pas | Instrument |
|---|---|
| Implementarea unui folder, a unui repository sau a unui șablon | `deploy` |
| Așteptarea rezultatului, citirea cauzei unui eșec | `deployment_status`, `explain_failure` |
| Citirea jurnalului de rulare sau a unui jurnal de build | `logs` |
| Revenirea la o implementare anterioară | `rollback` (dumneavoastră îl confirmați) |
| Crearea unei baze de date, interogarea ei doar în citire | `add_database`, `query_database` |
| Restaurarea la un moment dat, într-o bază de date nouă, alături de cea veche | `restore_database` |
| Adăugarea unui domeniu, configurarea e-mailului trimis din aplicație | `add_domain`, `mail_setup` |

- **Bani:** niciun instrument Figala nu poate plăti, schimba planul sau șterge un proiect. În schimb, agentul vă oferă un link. Un
  plan are un preț fix, așa că o buclă de implementări nu modifică factura.
- **Secrete:** niciun rezultat nu conține valoarea unui secret, o parolă sau un token.
- **Înainte de a avea un cont:** serverul local implementează mai întâi folderul și vă oferă un link pentru a prelua aplicația.
  [Implementarea înainte de autentificare](../claim.md).

Pentru a încerca, instalați CLI-ul și adăugați serverul în Claude Code:

```bash
npm i -g figala
claude mcp add --scope user figala -- figala mcp
```

Ceilalți clienți se găsesc la [Conectați-vă agentul](../agents.md). Apoi cereți:

<!-- prompt -->

> Implementează această aplicație pe Figala, cu o bază de date Postgres, și spune-mi când este online.

<!-- /prompt -->

## Când se potrivește mai bine o altă platformă

- **Aplicația dumneavoastră este un front end Next.js care are nevoie de o rețea edge sau de multe regiuni:** Vercel. Figala rulează într-o singură regiune,
  Nuremberg.
- **Folosiți deja Railway, Render sau Fly.io:** serverele lor acoperă implementările, jurnalele și bazele de date. Un server MCP în sine
  nu este un motiv pentru a vă muta.
- **Construiți pe Workers:** Cloudflare.
- **Doriți un singur server întreg pentru multe proiecte mici:** Pethost îl vinde la un preț fix.

## Întrebări

### Este un server MCP mai bun decât un CLI pentru un agent?

Pentru un agent într-un terminal, cele două sunt apropiate: acesta poate rula la fel de bine un CLI cu ieșire JSON. Un server MCP ajută acolo unde
nu există terminal (claude.ai, ChatGPT) și își descrie singur instrumentele pentru model. Figala le are pe ambele, cu aceleași
funcții.

### Poate agentul să facă singur un rollback?

Pe Figala poate porni rollback-ul, iar dumneavoastră îl confirmați. Claude Code vă întreabă la fiecare apel; într-o rulare fără o persoană prezentă,
refuză pasul și nu se schimbă nimic.

### Ce clienți funcționează?

Orice client care acceptă MCP prin HTTP sau stdio. Am verificat Figala cu Claude Code, Codex și claude.ai.
