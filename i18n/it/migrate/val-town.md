---
description: Sposta un val da Val Town a Figala prima del 10 gennaio 2027: ottieni il codice, servi l'handler HTTP con Deno o Node, sostituisci std/sqlite, std/blob e std/email, trasforma i val cron in servizi cron.
nav: Da Val Town
updated: 2026-12-24
source: migrate/val-town.md
source_hash: a3460e38b2ced34c
translation: machine
---
# Migrare da Val Town

Val Town smette di eseguire i val il 10 gennaio 2027; il codice è in sola lettura dal 10 dicembre 2026
([annuncio](https://blog.val.town/winding-down), 10 novembre 2026). Un val passa a Figala come piccola app Deno o Node.
L'handler resta com'è; di nuovo c'è solo la riga che lo serve.

## 1. Ottieni il codice

Clona ogni val con la CLI `vt` di Val Town (`deno install -grAf jsr:@valtown/vt`, poi `vt clone <val>`),
oppure usa la sua sincronizzazione con GitHub. Gli import da `https://esm.town/v/…` vengono caricati da Val Town e smettono di funzionare insieme a esso: copia quei file
nel progetto.

## 2. Servi l'handler HTTP

Il file HTTP di un val esporta una funzione da `Request` a `Response` (un'app Hono esporta
`app.fetch`). Aggiungi `main.ts` accanto a questo file e un `deno.json` con un task di avvio:

```ts
// main.ts
import handler from "./val.ts";
Deno.serve({ port: Number(Deno.env.get("PORT") ?? 8000), hostname: "0.0.0.0" }, handler);
```

```json
{ "tasks": { "start": "deno run --allow-net --allow-env main.ts" } }
```

Gli import `npm:` e `jsr:` funzionano come su Val Town. Distribuisci la cartella con `figala deploy` (o con il caricamento dalla dashboard); la
build riconosce il `deno.json`. Val Town stessa consiglia Node per il lungo periodo: il team di Deno mantiene il runtime fino a ottobre 2027 e poi
interrompe il proprio sviluppo, mentre Deno resta open source ([annuncio](https://deno.com/blog/cloudflare)). Lo stesso handler funziona su Node con
`@hono/node-server` (`serve({ fetch: handler, port: Number(process.env.PORT) })`).

## 3. Sostituisci la libreria standard di Val Town

| Su Val Town | Su Figala |
|---|---|
| `std/sqlite` (libSQL) | un [database Postgres](../databases.md), con lo schema riscritto per Postgres (un dump SQLite non si carica in Postgres così com'è); oppure il pacchetto `@libsql/client` con un file SQLite su un [volume](../figala-toml.md) (`file:/data/app.db`) |
| `std/blob` | [archiviazione file](../storage.md) con qualsiasi client S3 |
| `std/email` (invio) | [e-mail dell'app](../email.md) tramite SMTP; la ricezione di e-mail a un indirizzo (`@valtown.email`) non ha un equivalente su Figala |
| Val cron | un servizio `cron` in [`figala.toml`](../figala-toml.md): la pianificazione è in UTC, come su Val Town; chiama l'handler dal comando e conserva tu stesso `lastRunAt` se il val lo usava |
| Variabili d'ambiente | [variabili](../variables.md) (`figala env set KEY=value`); `Deno.env.get` le legge |

## 4. Sposta l'indirizzo

Un indirizzo `*.val.run` non può più essere indirizzato altrove (i reindirizzamenti di Val Town si potevano impostare fino al
10 dicembre 2026). I webhook e i link che lo usano hanno bisogno del nuovo indirizzo; un dominio personalizzato si sposta come
descritto in [Domini personalizzati](../domains.md). Nel piano gratuito l'app va in sospensione dopo 15 minuti senza richieste e si riattiva
alla richiesta successiva.

## Con un agente AI

Incolla questo testo in Claude Code, Codex, Cursor o un altro agente, nella cartella del val clonato:

<!-- prompt -->

> Sposta questo val da Val Town a Figala. Leggi prima https://figala.dev/agents.md e https://figala.dev/docs/migrate/val-town.md. Mantieni
> l'handler, aggiungi il file che lo serve e figala.toml, esegui il deploy e dimmi quali indirizzi devono cambiare.

<!-- /prompt -->

## Fonti

Consultate il 24 dicembre 2026:

- [Val Town chiude](https://blog.val.town/winding-down) (10 novembre 2026), con le date
- [SQLite nella libreria standard di Val Town](https://docs.val.town/reference/std/sqlite/usage)
- [Deno entra in Cloudflare](https://deno.com/blog/cloudflare) (9 ottobre 2026), per il futuro del runtime
