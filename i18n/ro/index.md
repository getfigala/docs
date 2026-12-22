---
description: Implementați prima aplicație pe Figala cu agentul dumneavoastră AI sau cu o singură comandă, chiar înainte de a avea un cont, apoi revendicați-o.
nav: Implementați prima aplicație
updated: 2026-11-20
source: index.md
source_hash: 88a19fbe4f6a942b
translation: machine
---
# Implementați prima aplicație

<!-- box: fit -->

### Pentru ce este Figala

Aplicații complete: servicii web, workeri în fundal, joburi cron, Postgres cu restaurare la un moment dat, stocare de fișiere
și e-mail al aplicației într-un singur proiect, la un preț lunar fix, cu datele în UE (Nuremberg). Agentul dumneavoastră AI le poate face pe toate.

### Pentru ce nu este

Lucrul cu GPU și rularea modelelor AI, funcțiile edge, căsuțele de e-mail și newsletterele. O cerere poate dura cel mult 125 de secunde,
iar o încărcare poate avea cel mult 100 MB.

<!-- /box -->

Această pagină vă duce la prima dumneavoastră aplicație online. Există două căi: agentul dumneavoastră o implementează sau rulați o singură comandă. Ambele
pornesc fără cont; la final primiți un link care mută proiectul în contul dumneavoastră.

## 1. Conectați agentul

Serverul MCP local face parte din comanda `figala`, așa că instalați-o mai întâi (Node.js 22 sau mai nou):

```bash
npm i -g figala
```

Apoi adăugați-l la agentul dumneavoastră:

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --scope user figala -- figala mcp
```

#### Codex

```bash
codex mcp add figala -- figala mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "command": "figala", "args": ["mcp"] } } }
```

#### VS Code

```bash
code --add-mcp '{"name":"figala","type":"stdio","command":"figala","args":["mcp"]}'
```

#### claude.ai, ChatGPT

```text
https://mcp.figala.dev/mcp
```

Serverul găzduit se autentifică prin OAuth în browser. Nu vă poate vedea calculatorul, așa că implementează depozite
și șabloane.

<!-- /tabs -->

Alți agenți și pluginurile cu skill-uri: [Conectați agentul](agents.md).

## 2. Cereți-i să implementeze

Deschideți folderul aplicației în agentul dumneavoastră și scrieți:

<!-- prompt -->

> Pune această aplicație pe Figala.

<!-- /prompt -->

Agentul citește folderul, scrie un `figala.toml` dacă aplicația are nevoie de unul și o implementează. Dacă aplicația are nevoie de o bază de date,
o creează și îi transmite aplicației adresa acesteia ca variabilă. Build-ul pornește imediat, fără cont.

## 3. Revendicați proiectul

La final, agentul vă dă un link de revendicare. Deschideți-l, autentificați-vă cu GitHub, Google sau e-mail, iar proiectul este al dumneavoastră.

1. **Deschideți linkul.** Acesta arată ce a fost implementat: serviciile, baza de date, adresa.
2. **Autentificați-vă sau creați un cont.** Proiectul se mută în organizația dumneavoastră personală ca proiect gratuit, la `<name>.figala.app`.
   Nu este nevoie de card; domeniul propriu și o aplicație care nu intră niciodată în repaus sunt incluse în Pro.
3. **Gata.** Conectați GitHub, iar fiecare push declanșează o implementare.

O aplicație implementată înainte de autentificare vă așteaptă o oră; un link de revendicare funcționează 15 minute, iar `figala claim` generează unul
nou. Mai multe: [Implementare înainte de autentificare](claim.md).

## 4. Același lucru fără agent

Din folderul aplicației, fără să instalați nimic:

```bash
npx figala deploy
```

CLI-ul împachetează folderul (fără `.git`, `node_modules`, `.env*` și ce exclude `.gitignore`), rulează build-ul, așteaptă
până când aplicația este online și afișează adresa. Fiecare comandă are ieșire `--json`; rulat de un agent sau în CI, nu pune niciodată
întrebări. Dacă este necesară autentificarea, se încheie cu codul de ieșire 3, iar linkul apare în ieșire.

## Limite pentru prima zi

| Ce | Limită | Ce trebuie făcut |
|---|---|---|
| Corpul cererii | 100 MB | Încărcați fișierele mari direct în stocarea de fișiere, cu un URL presemnat. |
| Timp de răspuns | 125 s | Răspunsul trebuie să înceapă până atunci; munca mai lungă își are locul într-un job sau într-un worker. |
| Conexiune activă | 30 s | SSE și WebSocket trimit un heartbeat cel puțin la acest interval. |
| Cookie-uri sub `figala.app` | neizolate | Nu setați niciodată un cookie pe domeniul părinte; folosiți domeniul propriu pentru o aplicație sensibilă. |
| Secrete | nu în fișier | Cheile și parolele sunt variabile (`figala env set`), niciodată în `figala.toml`. |

Toate limitele, prezentate onest: [Limite](limits.md).

## Ce urmează

<!-- next -->

- [Frameworkuri](frameworks/README.md): Next.js, Nuxt, React Router, Nitro și Astro, cu configurația testată.
- [figala.toml](figala-toml.md): servicii, baze de date și variabile într-un singur fișier.
- [Domenii proprii](domains.md): înregistrările de setat, pentru fiecare furnizor DNS, inclusiv pentru domeniul rădăcină (apex).

<!-- /next -->
