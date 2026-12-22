---
description: Notifiche da Figala via e-mail, webhook, Slack, Discord e Telegram: gli eventi, la richiesta webhook firmata e come verificarla, i nuovi tentativi per 24 ore e come collegare ciascun canale.
nav: Notifiche e webhook
updated: 2026-12-05
source: webhooks.md
source_hash: 4f33184b944616d3
translation: machine
---
# Notifiche e webhook

Figala ti avvisa quando qualcosa richiede la tua attenzione: un deployment non è riuscito, un dominio è online, un limite è vicino, un
backup non riesce. Ogni evento può arrivare via e-mail, al tuo endpoint come webhook firmato e a Slack, Discord o
Telegram. Scegli per ogni evento nella pagina **Notifiche** delle impostazioni della tua organizzazione, oppure con
l'[API](/docs/api).

## Canali

| Canale | Come collegarlo | Cosa arriva |
|---|---|---|
| E-mail | sempre attivo | un messaggio a ogni proprietario e amministratore con un indirizzo verificato |
| Webhook | un tuo URL https | un `POST` JSON firmato per ogni evento |
| Slack | un URL di incoming webhook (`https://hooks.slack.com/services/…`) | un breve messaggio con un link |
| Discord | un URL di webhook del canale (`https://discord.com/api/webhooks/…`) | un breve messaggio con un link; le menzioni sono disattivate |
| Telegram | un link monouso al bot di Figala, in una chat privata o in un gruppo | un breve messaggio con un link |

Un'organizzazione può avere fino a 10 canali. Un nuovo canale Slack, Discord o Telegram riceve subito un messaggio di test.
Le destinazioni sono archiviate cifrate; la dashboard e l'API mostrano solo l'host e gli ultimi quattro caratteri.

## Eventi

| Evento | Quando | E-mail predefinita |
|---|---|---|
| `deployment.failed` | una build o un avvio non è riuscito, in qualsiasi ambiente | sì |
| `deployment.succeeded` | un nuovo deployment è online in produzione | no |
| `deployment.rolled_back` | un rollback è online in produzione | no |
| `deployment.created` | un deployment è stato messo in coda | no |
| `preview.approval_required` | una pull request da un fork attende la tua approvazione | sì |
| `job.finished` | un job una tantum è terminato o non è riuscito | no |
| `service.crashed` | un servizio online in produzione continua a riavviarsi: 3 riavvii in 10 minuti, oppure 4 in 30; `data.restarts` contiene il numero e la finestra, `data.exit` l'ultimo codice di uscita | sì |
| `service.oom` | un servizio online in produzione ha esaurito la memoria ed è stato riavviato; `data.memory.limit_mb` è il suo limite, `data.memory.plan_limit_mb` la memoria per le app che il piano assegna al progetto, `data.memory.instances` il numero di istanze in cui viene eseguito (condividono quella memoria) | sì |
| `domain.verified` | un dominio personalizzato è verificato e il suo certificato è in fase di emissione | sì |
| `certificate.issued` | un dominio personalizzato è online su HTTPS | sì |
| `domain.failed` | la configurazione di un dominio personalizzato è bloccata o i suoi record non ci sono più | sì |
| `domain.down` | un dominio personalizzato online ha smesso di rispondere (tre controlli consecutivi dall'esterno: nessuna connessione o un 5xx); una volta per interruzione | sì |
| `domain.recovered` | il dominio risponde di nuovo dopo un'interruzione; `data.domain.down_minutes` ne è la durata | sì |
| `certificate.expiring` | il certificato di un dominio personalizzato online scade entro 7 giorni (il rinnovo è bloccato) | sì |
| `mail.domain_verified` | un dominio di invio per l'e-mail dell'app è pronto | sì |
| `mail.domain_failed` | un dominio di invio non può inviare (record rimossi, configurazione scaduta, in pausa) | sì |
| `mail.suspended` | l'invio dell'e-mail dell'app è stato sospeso (bounce o segnalazioni oltre la soglia) | sì |
| `quota.warning` | un limite è all'80% | sì |
| `quota.reached` | un limite è stato raggiunto | sì |
| `project.plan_changed` | un progetto è passato a un altro piano, per esempio di nuovo al piano gratuito quando un contratto a pagamento è terminato | sì |
| `project.paused` | un progetto gratuito viene messo in pausa dopo 7 giorni senza traffico reale | sempre |
| `project.deletion_warning` | un progetto gratuito in pausa verrà eliminato tra 30 o tra 7 giorni; è in preparazione una nuova esportazione dei suoi dati, scaricabile dalla pagina del progetto per 7 giorni una volta completata | sempre |
| `project.deleted` | un progetto gratuito in pausa è stato eliminato dopo sei mesi | sempre |
| `billing.payment_failed` | un pagamento non è riuscito | sempre |
| `database.backup_failed` | il backup continuo di un database non riesce | sì |
| `database.restore_test_failed` | il test di ripristino mensile di un database non è riuscito | sì |
| `database.restored` | un ripristino è terminato | no |
| `security.scan_findings` | il controllo prima del deploy ha trovato un segreto nel codice, una vulnerabilità critica o un `.env` incluso in un commit | sempre |
| `maintenance.scheduled` | Figala ha annunciato una manutenzione della piattaforma: pianificata con almeno 5 giorni di anticipo, una correzione di sicurezza urgente con un preavviso più breve; `data.maintenance` contiene il titolo, il tipo, l'inizio, la fine e i componenti interessati | sempre |
| `maintenance.reminder` | la manutenzione annunciata inizia tra 24 ore | sempre |
| `maintenance.canceled` | la manutenzione annunciata non avrà luogo; `data.maintenance.cancel_reason` ne indica il motivo | sempre |

`service.crashed` e `service.oom` arrivano al massimo una volta all'ora per servizio, e ciascuno al massimo una volta al giorno per lo stesso
deployment; non vengono inviati mentre il servizio viene distribuito, è in sospensione o è fermo. Un crash durante un deploy arriva come `deployment.failed`.

L'e-mail non può essere disattivata per `billing.payment_failed`, `security.scan_findings`, gli eventi dei progetti gratuiti
(`project.paused`, `project.deletion_warning`, `project.deleted`) e la manutenzione della piattaforma (`maintenance.*`; lo stato
in tempo reale e ogni incidente sono su https://status.getfigala.com). Un nuovo canale webhook, Slack, Discord o Telegram riceve
i deployment non riusciti e quelli andati online, i crash e i riavvii per memoria esaurita in produzione, le anteprime in attesa di approvazione,
i domini, gli eventi dei progetti gratuiti, i backup e i test di ripristino non riusciti, i risultati dei controlli di sicurezza e la manutenzione della piattaforma; puoi modificarlo per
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
- `ping` è l'evento di test (da **Invia test** nella pagina, oppure `POST /v1/webhooks/{id}/test`).
- Rispondi con un qualsiasi `2xx` entro 10 secondi. I reindirizzamenti non vengono seguiti.

## Verifica la firma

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

Dopo la rotazione di un segreto, per 24 ore ogni richiesta contiene due valori `v1`, uno con il segreto nuovo e uno con il
precedente, così puoi passare al nuovo senza perdere alcun evento.

## Nuovi tentativi

Una consegna che non riceve un `2xx` viene ritentata circa 1 minuto, 5 minuti, 30 minuti, 2 ore, 6 ore, 12 ore
e 24 ore dopo l'evento (8 tentativi). Un `429` con `Retry-After` viene rispettato. Dopo 10 consegne consecutive non riuscite
il canale viene disattivato e i proprietari ricevono un'e-mail; riattivalo nella pagina. I canali Slack e Discord vengono
disattivati subito quando la destinazione non esiste più (il canale è stato archiviato o il webhook eliminato), quelli Telegram quando il bot
è stato bloccato o rimosso dal gruppo. Le ultime 50 consegne di un canale, con il codice di risposta, sono nella pagina
e su `GET /v1/notification-channels/{id}/deliveries`; una consegna non riuscita può essere inviata di nuovo.

## Indirizzi dei webhook

L'URL deve iniziare con `https://`, non contenere nome utente né password, usare la porta 443 o 1024-65535 e risolversi solo in indirizzi
pubblici. Questo viene verificato quando aggiungi il webhook e di nuovo prima di ogni richiesta, e la richiesta va
all'indirizzo che è stato verificato.

## Collega Slack, Discord o Telegram

- **Slack:** in Slack, crea un incoming webhook per il canale (un'app con Incoming Webhooks attivato), copia il suo
  URL e incollalo nella pagina sotto **Slack**.
- **Discord:** nelle impostazioni del canale, **Integrazioni**, **Webhook**, crea un webhook, copia il suo URL e incollalo sotto
  **Discord**.
- **Telegram:** scegli **Collega** sotto **Telegram**. Il link apre il bot di Figala; premi **Avvia** (oppure scegli un gruppo a cui
  aggiungere il bot). Il link è valido per 30 minuti e funziona una sola volta.
