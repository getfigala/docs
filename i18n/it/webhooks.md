---
description: Notifiche di Figala via e-mail, webhook, Slack, Discord e Telegram: gli eventi, la richiesta webhook firmata e come verificarla, i nuovi tentativi per 24 ore e come collegare ogni canale.
nav: Notifiche e webhook
updated: 2026-12-23
source: webhooks.md
source_hash: 1c53cdead4126fec
translation: machine
---
# Notifiche e webhook

Figala ti avvisa quando qualcosa richiede la tua attenzione: un deployment è fallito, un dominio è andato online, un limite è vicino, un
backup non riesce. Ogni evento può essere inviato via e-mail, al tuo endpoint come webhook firmato e a Slack, Discord o
Telegram. Puoi scegliere per ogni evento nella pagina **Notifications** delle impostazioni della tua organizzazione oppure con
l'[API](/docs/api).

## Canali

| Canale | Come collegarlo | Che cosa arriva |
|---|---|---|
| E-mail | sempre attivo | un messaggio a ogni proprietario e amministratore con un indirizzo verificato |
| Webhook | un tuo URL https | una richiesta `POST` JSON firmata per ogni evento |
| Slack | l'URL di un webhook in entrata (`https://hooks.slack.com/services/…`) | un breve messaggio con un link |
| Discord | l'URL di un webhook del canale (`https://discord.com/api/webhooks/…`) | un breve messaggio con un link; le menzioni sono disattivate |
| Telegram | un link monouso al bot di Figala, in una chat privata o in un gruppo | un breve messaggio con un link |

Un'organizzazione può avere fino a 10 canali. Un nuovo canale Slack, Discord o Telegram riceve subito un messaggio di prova.
Le destinazioni sono archiviate in forma cifrata; la dashboard e l'API mostrano solo l'host e gli ultimi quattro caratteri.

## Eventi

| Evento | Quando | E-mail per impostazione predefinita |
|---|---|---|
| `deployment.failed` | una build o un avvio è fallito, in qualsiasi ambiente | sì |
| `deployment.succeeded` | un nuovo deployment è online in produzione | no |
| `deployment.rolled_back` | un rollback è online in produzione | no |
| `deployment.created` | un deployment è stato messo in coda | no |
| `preview.approval_required` | una pull request da un fork attende la tua approvazione | sì |
| `job.finished` | un job una tantum è terminato o è fallito | no |
| `service.crashed` | un servizio online in produzione continua a riavviarsi: 3 riavvii in 10 minuti oppure 4 in 30; `data.restarts` contiene il numero e l'intervallo di tempo, `data.exit` l'ultimo codice di uscita | sì |
| `service.oom` | un servizio online in produzione ha esaurito la memoria ed è stato riavviato; `data.memory.limit_mb` è il suo limite, `data.memory.plan_limit_mb` la memoria per le app del progetto prevista dal suo piano, `data.memory.instances` il numero di istanze in cui viene eseguito (che condividono quella memoria) | sì |
| `service.down` | un'app online di un progetto a pagamento ha smesso di rispondere al suo indirizzo `figala.app` (tre controlli di fila dall'esterno: nessuna connessione o un 5xx); una volta per ogni interruzione | sì |
| `service.recovered` | l'app risponde di nuovo dopo un'interruzione; `data.outage.down_minutes` è la durata | sì |
| `service.errors` | molte richieste a un'app online di un progetto a pagamento terminano con un errore del server: almeno 10 risposte con un 5xx in 5 minuti e almeno il 20% del totale; `data.errors` contiene il conteggio, il numero di richieste e la percentuale | sì |
| `domain.verified` | un dominio personalizzato è verificato e il suo certificato è in fase di emissione | sì |
| `certificate.issued` | un dominio personalizzato è online tramite HTTPS | sì |
| `domain.failed` | la configurazione di un dominio personalizzato è bloccata o i suoi record non ci sono più | sì |
| `domain.down` | un dominio personalizzato online ha smesso di rispondere (tre controlli di fila dall'esterno: nessuna connessione o un 5xx); una volta per ogni interruzione | sì |
| `domain.recovered` | il dominio risponde di nuovo dopo un'interruzione; `data.domain.down_minutes` è la durata | sì |
| `certificate.expiring` | il certificato di un dominio personalizzato online scade entro 7 giorni (il rinnovo è bloccato) | sì |
| `mail.domain_verified` | un dominio di invio per l'e-mail dell'app è pronto | sì |
| `mail.domain_failed` | un dominio di invio non può inviare (record non più presenti, configurazione scaduta, in pausa) | sì |
| `mail.suspended` | l'invio dell'e-mail dell'app è stato sospeso oppure l'indirizzo condiviso è stato chiuso per il progetto (messaggi respinti o segnalazioni di spam oltre la soglia) | sì |
| `quota.warning` | un limite è all'80% | sì |
| `quota.reached` | un limite è stato raggiunto | sì |
| `project.plan_changed` | un progetto è passato a un altro piano, per esempio è tornato al piano gratuito al termine di un contratto a pagamento | sì |
| `project.paused` | un progetto gratuito viene messo in pausa dopo 7 giorni senza traffico reale | sempre |
| `project.deletion_warning` | un progetto gratuito in pausa sarà eliminato tra 30 o tra 7 giorni; è in preparazione una nuova esportazione dei suoi dati, scaricabile dalla pagina del progetto per 7 giorni una volta completata | sempre |
| `project.deleted` | un progetto gratuito in pausa è stato eliminato dopo sei mesi | sempre |
| `billing.payment_failed` | un pagamento non è riuscito | sempre |
| `database.backup_failed` | il backup continuo di un database non riesce | sì |
| `database.restore_test_failed` | il test di ripristino mensile di un database è fallito | sì |
| `database.restored` | un ripristino è terminato | no |
| `security.scan_findings` | il controllo prima del deploy ha trovato un segreto nel codice, una vulnerabilità critica o un `.env` incluso in un commit | sempre |
| `maintenance.scheduled` | Figala ha annunciato una manutenzione della piattaforma: se pianificata, con almeno 5 giorni di anticipo; per una correzione di sicurezza urgente, con un preavviso più breve; `data.maintenance` contiene il titolo, il tipo, l'inizio, la fine e i componenti interessati | sempre |
| `maintenance.reminder` | la manutenzione annunciata inizia tra 24 ore | sempre |
| `maintenance.canceled` | la manutenzione annunciata non avrà luogo; `data.maintenance.cancel_reason` indica il motivo | sempre |

`service.crashed`, `service.oom` e `service.errors` arrivano al massimo una volta all'ora per servizio, e ciascuno di essi al massimo una volta
al giorno per lo stesso deployment; non vengono inviati mentre il servizio è in fase di deploy, è in sospensione o è fermo. Un arresto anomalo durante un deploy arriva come
`deployment.failed`.

Il controllo di disponibilità è una richiesta `GET /` al minuto da una macchina a Helsinki, esterna alla piattaforma. Un'app con un dominio personalizzato online viene
controllata su quel dominio (`domain.down`, `domain.recovered`), ogni altra app di un progetto a pagamento sul suo indirizzo `figala.app`. Qualsiasi
risposta inferiore a 500 indica che l'app è raggiungibile, anche una pagina di login o un 404. Le app dei progetti gratuiti non vengono controllate: le richieste le terrebbero
attive.

L'e-mail non può essere disattivata per `billing.payment_failed`, `security.scan_findings`, gli eventi dei progetti gratuiti
(`project.paused`, `project.deletion_warning`, `project.deleted`) e la manutenzione della piattaforma (`maintenance.*`; lo stato
in tempo reale e tutti gli incidenti sono su https://status.getfigala.com). Un nuovo canale webhook, Slack, Discord o Telegram riceve
i deployment falliti e quelli online, le interruzioni, gli errori del server, gli arresti anomali e i riavvii per memoria esaurita in produzione, le anteprime in attesa di approvazione,
i domini, gli eventi dei progetti gratuiti, i backup e i test di ripristino non riusciti, i problemi di sicurezza rilevati e la manutenzione della piattaforma; puoi modificare questa scelta per ogni
evento.

## La richiesta webhook

```http
POST /your/endpoint HTTP/1.1
Content-Type: application/json
User-Agent: Figala-Webhooks/1 (+https://figala.dev/docs/webhooks)
Figala-Event: deployment.failed
Figala-Event-Id: evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB
Figala-Delivery: 01JD7Q2X6B8N4P2R7S5T3V9W1X
Figala-Signature: t=1763812345,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd

{"id":"evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB","type":"deployment.failed","created_at":"2026-11-22T10:12:25.000Z",
 "org":{"id":"…","slug":"acme"},"project":{"id":"…","name":"shop"},
 "data":{"deployment":{"id":"…","status":"failed","trigger":"build","reason":"build.step_failed: …"},
         "service":{"id":"…","name":"web"},"environment":{"id":"…","name":"production","kind":"production"}}}
```

- `id` è lo stesso a ogni nuovo tentativo dello stesso evento: elabora ogni `id` una sola volta.
- `ping` è l'evento di prova (da **Send test** nella pagina o con `POST /v1/webhooks/{id}/test`).
- Rispondi con un qualsiasi `2xx` entro 10 secondi. I reindirizzamenti non vengono seguiti.

## Verificare la firma

Il segreto di firma (`fgl_whsec_…`) viene mostrato una sola volta, quando crei il webhook o ne ruoti il segreto. La firma è
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Calcolala sul corpo grezzo, prima di analizzare il JSON, e rifiuta un
`t` che si discosta di più di 5 minuti dal tuo orologio.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyFigala(header, rawBody, secret, toleranceSeconds = 300) {
  const parts = Object.groupBy(header.split(","), (p) => p.slice(0, p.indexOf("=")));
  const t = Number(parts.t?.[0]?.slice(2));
  if (!Number.isInteger(t) || Math.abs(Date.now() / 1000 - t) > toleranceSeconds) return false;
  const expected = createHmac("sha256", secret).update(`${t}.`).update(rawBody).digest();
  return (parts.v1 ?? []).some((p) => {
    const got = Buffer.from(p.slice(3), "hex");
    return got.length === expected.length && timingSafeEqual(got, expected);
  });
}
```

Dopo la rotazione di un segreto, ogni richiesta contiene due valori `v1` per 24 ore, uno con il segreto nuovo e uno con quello
precedente, così puoi effettuare il passaggio senza perdere alcun evento.

## Nuovi tentativi

Una consegna che non riceve un `2xx` viene ritentata a circa 1 minuto, 5 minuti, 30 minuti, 2 ore, 6 ore, 12 ore
e 24 ore dall'evento (8 tentativi). Un `429` con `Retry-After` viene rispettato. Dopo 10 consegne fallite di fila
il canale viene disattivato e i proprietari ricevono un'e-mail; riattivalo nella pagina. I canali Slack e Discord vengono
disattivati subito quando la destinazione non esiste più (il canale è stato archiviato o il webhook eliminato), quelli Telegram quando il bot
è stato bloccato o rimosso dal gruppo. Le ultime 50 consegne di un canale, con il codice di risposta, sono nella pagina
e all'indirizzo `GET /v1/notification-channels/{id}/deliveries`; una consegna fallita può essere inviata di nuovo.

## Indirizzi dei webhook

L'URL deve iniziare con `https://`, non contenere nome utente o password, usare la porta 443 o 1024-65535 e risolversi solo in indirizzi
pubblici. Questo viene controllato quando aggiungi il webhook e di nuovo prima di ogni richiesta, e la richiesta viene inviata
all'indirizzo che è stato controllato.

## Collegare Slack, Discord o Telegram

- **Slack:** in Slack, crea un webhook in entrata per il canale (un'app con Incoming Webhooks attivato), copia il suo
  URL e incollalo nella pagina sotto **Slack**.
- **Discord:** nelle impostazioni del canale, **Integrations**, **Webhooks**, crea un webhook, copia il suo URL e incollalo sotto
  **Discord**.
- **Telegram:** scegli **Connect** sotto **Telegram**. Il link apre il bot di Figala; premi **Start** (oppure scegli un gruppo a cui
  aggiungere il bot). Il link è valido per 30 minuti e funziona una sola volta.
