---
description: Diciassette piattaforme di hosting con un server MCP ufficiale, confrontate in base a ciò che un agente può farci: distribuire una cartella locale, leggere i log, eseguire un rollback, creare un database Postgres e ripristinarlo a un momento preciso.
nav: Hosting con un server MCP
updated: 2026-12-23
source: choose/hosting-with-mcp-server.md
source_hash: ece929726d875520
translation: machine
---
# Hosting di app con un server MCP che distribuisce, legge i log ed esegue rollback

**Risposta breve.** Quasi tutte le piattaforme per app hanno ormai un server MCP ufficiale, quindi un agente come Claude Code, Cursor o
Codex può distribuire (deploy) sulla maggior parte di esse. Le differenze stanno in ciò che succede quando qualcosa va storto. Per tornare a una
versione precedente abbiamo trovato uno strumento documentato in Vercel, Pethost e Figala. Per ripristinare un database Postgres a un momento preciso ne
abbiamo trovato uno in Railway, Fly.io, Sliplane e Figala. Se il tuo progetto è una cartella senza repository Git, guarda Netlify,
Railway, Heroku, Koyeb, Pethost, Hostim.dev o Figala.

Questa pagina è scritta da Figala. Le informazioni sugli altri provengono dalla loro documentazione, dai loro repository e dai pacchetti
che hanno pubblicato, consultati il 23 dicembre 2026 ed elencati in [Fonti](sources.md#hosting-with-an-mcp-server).

## Il confronto

**Sì** significa che esiste uno strumento o una dichiarazione del fornitore al riguardo. **In parte** significa che funziona con una restrizione, spiegata
sotto le tabelle. **Non documentato** significa che non abbiamo trovato alcuna dichiarazione in un senso o nell'altro: potrebbe comunque funzionare.

### Deployment, log e ritorno a una versione precedente

| Piattaforma | Distribuisce una cartella locale | Log di runtime e di build | Torna a una versione precedente |
|---|---|---|---|
| **Figala** | sì, il server locale | entrambi | sì, `rollback` |
| **Vercel** | in parte: contenuto dei file, fino a 300 file e 4 MiB | entrambi | sì, `request_rollback` |
| **Netlify** | sì | log delle richieste | non documentato |
| **Render** | non documentato | entrambi | non documentato |
| **Railway** | sì, il server locale | entrambi | non documentato |
| **Fly.io** | non documentato | entrambi | in parte: distribuisce un commit o un'immagine precedente |
| **Heroku** | sì, il server locale | runtime | non documentato |
| **Cloudflare** | non documentato | entrambi | sì per Pages, tramite uno strumento generico |
| **DigitalOcean** | non documentato | entrambi | non documentato |
| **Northflank** | non documentato | sì, `diagnose` | non documentato |
| **Koyeb** | sì | entrambi | non documentato |
| **Zeabur** | non documentato | entrambi | non documentato |
| **Sliplane** | non documentato | runtime | in parte: distribuisce un tag precedente dell'immagine |
| **Clever Cloud** | no | runtime | in parte: distribuisce un commit precedente |
| **Pethost** | sì | entrambi | sì, `DeployProject` con un deployment precedente |
| **Nodion** | in parte: un push al suo remote Git | sì | non documentato |
| **Hostim.dev** | sì | entrambi | non documentato |

### Database e dominio

| Piattaforma | Crea Postgres | Ripristina Postgres a un momento preciso | Aggiunge un dominio personalizzato |
|---|---|---|---|
| **Figala** | sì | sì, in un nuovo database | sì |
| **Vercel** | non documentato | non documentato | sì |
| **Netlify** | in parte: solo istruzioni | non documentato | non documentato |
| **Render** | sì | non documentato | non documentato |
| **Railway** | sì | sì, con il piano Pro, se la funzione era stata attivata in precedenza | sì, il server locale |
| **Fly.io** | sì | sì, in un nuovo cluster | no, i certificati sono in sola lettura |
| **Heroku** | in parte: uno strumento generico per i componenti aggiuntivi | non documentato | non documentato |
| **Cloudflare** | non documentato (D1 è SQLite) | non documentato per Postgres | sì |
| **DigitalOcean** | sì | non documentato | sì |
| **Northflank** | sì | non documentato | non documentato |
| **Koyeb** | non documentato | non documentato | non documentato |
| **Zeabur** | in parte: da un template | non documentato | sì |
| **Sliplane** | sì | sì, in un nuovo database | sì |
| **Clever Cloud** | sì, tramite uno strumento generico | non documentato | sì, tramite uno strumento generico |
| **Pethost** | sì | non documentato; ripristina snapshot | sì |
| **Nodion** | sì | non documentato | non documentato |
| **Hostim.dev** | sì | no | sì |

### Indirizzi

| Piattaforma | Indirizzo del server o comando |
|---|---|
| **Figala** | `https://mcp.figala.dev/mcp`, oppure `figala mcp` sul tuo computer |
| **Vercel** | `https://mcp.vercel.com` |
| **Netlify** | `https://mcp.netlify.com/mcp`, oppure `npx -y @netlify/mcp` |
| **Render** | `https://mcp.render.com/mcp` |
| **Railway** | `https://mcp.railway.com`, oppure `railway mcp local` |
| **Fly.io** | `https://mcp.fly.io` |
| **Heroku** | `https://mcp.heroku.com/mcp`, oppure `heroku mcp:start` |
| **Cloudflare** | `https://mcp.cloudflare.com/mcp` |
| **DigitalOcean** | `https://mcp.digitalocean.com/mcp` |
| **Northflank** | `https://mcp.northflank.com/mcp` |
| **Koyeb** | `npx -y @koyeb/mcp-server` |
| **Zeabur** | `npx @zeabur/mcp-server` |
| **Sliplane** | `https://mcp.sliplane.io` |
| **Clever Cloud** | installato dal suo repository |
| **Pethost** | `https://mcp.pethost.dev/mcp` |
| **Nodion** | `https://mcp.nodion.net/mcp` |
| **Hostim.dev** | `hostim mcp` |

Per Scalingo non abbiamo trovato alcun server MCP ufficiale né nella sua documentazione né nella sua organizzazione GitHub.

Un elenco di strumenti non è l'intera piattaforma. Render, per esempio, offre rollback e ripristino a un momento preciso nella sua dashboard;
le tabelle dicono solo che cosa fanno gli strumenti MCP documentati. Railway ha due server con strumenti diversi. Anche Cloudflare, Clever Cloud
e Northflank hanno uno strumento generico che può raggiungere una parte della loro API più ampia rispetto agli strumenti con un nome specifico.

## Che cosa verificare prima di lasciare che un agente distribuisca

1. **Vede i tuoi file?** Un server remoto non può leggere il tuo computer. O il progetto si trova in un repository Git, oppure ti
   serve un server locale o una CLI.
2. **Può leggere perché un deployment è fallito?** Senza il log di build e il log di runtime l'agente tira a indovinare.
3. **Può annullare?** Cerca un rollback dell'app e un ripristino del database. Sono due cose diverse: tornare
   alla versione precedente non recupera le righe eliminate.
4. **Chi conferma un passaggio distruttivo?** L'agente dovrebbe chiedertelo prima di un rollback, di un ripristino o di un'eliminazione.
5. **Chi può spendere?** Con la fatturazione a consumo, un agente che aggiunge servizi o distribuisce in un ciclo continuo modifica la tua fattura.
6. **I segreti raggiungono il modello?** Tutto ciò che uno strumento restituisce entra nel contesto del modello.

## Come funziona su Figala

Gli strumenti sono gli stessi su entrambi i server; il [riferimento MCP](../mcp.md) li elenca tutti con i relativi parametri.

| Passaggio | Strumento |
|---|---|
| Distribuire una cartella, un repository o un template | `deploy` |
| Attendere il risultato, leggere la causa di un errore | `deployment_status`, `explain_failure` |
| Leggere il log di runtime o un log di build | `logs` |
| Tornare a un deployment precedente | `rollback` (lo confermi tu) |
| Creare un database, interrogarlo in sola lettura | `add_database`, `query_database` |
| Ripristinare a un momento preciso, in un nuovo database accanto a quello vecchio | `restore_database` |
| Aggiungere un dominio, configurare le e-mail dell'app | `add_domain`, `mail_setup` |

- **Denaro:** nessuno strumento di Figala può pagare, cambiare il piano o eliminare un progetto. L'agente ti dà invece un link. Un
  piano ha un prezzo fisso, quindi una serie continua di deployment non modifica la fattura.
- **Segreti:** nessun risultato contiene il valore di un segreto, una password o un token.
- **Prima di avere un account:** il server locale distribuisce prima la cartella e ti dà un link per rivendicare l'app.
  [Distribuire prima di accedere](../claim.md).

Per provarlo, installa la CLI e aggiungi il server a Claude Code:

```bash
npm i -g figala
claude mcp add --scope user figala -- figala mcp
```

Gli altri client si trovano in [Collega il tuo agente](../agents.md). Poi chiedi:

<!-- prompt -->

> Distribuisci questa app su Figala con un database Postgres e dimmi quando è online.

<!-- /prompt -->

## Quando un'altra piattaforma è più adatta

- **La tua app è un front end Next.js che ha bisogno di una rete edge o di molte regioni:** Vercel. Figala funziona in una sola regione,
  Norimberga.
- **Usi già Railway, Render o Fly.io:** i loro server coprono deployment, log e database. Un server MCP da solo non è
  un motivo per spostarsi.
- **Sviluppi su Workers:** Cloudflare.
- **Vuoi un intero server per molti piccoli progetti:** Pethost lo vende a un prezzo fisso.

## Domande

### Per un agente, un server MCP è meglio di una CLI?

Per un agente in un terminale le due soluzioni sono quasi equivalenti: può eseguire altrettanto bene una CLI con output JSON. Un server MCP è utile dove
non c'è un terminale (claude.ai, ChatGPT) e descrive da solo i propri strumenti al modello. Figala ha entrambi, con le stesse
funzioni.

### L'agente può eseguire un rollback da solo?

Su Figala può avviare il rollback, e tu lo confermi. Claude Code te lo chiede a ogni chiamata; in un'esecuzione senza una persona
rifiuta il passaggio e non cambia nulla.

### Quali client funzionano?

Qualsiasi client che supporti MCP tramite HTTP o stdio. Abbiamo verificato Figala con Claude Code, Codex e claude.ai.
