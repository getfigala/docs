---
description: Notificări de la Figala prin e-mail, webhook, Slack, Discord și Telegram: evenimentele, cererea webhook semnată și cum o verificați, reîncercările timp de 24 de ore și cum conectați fiecare canal.
nav: Notificări și webhook-uri
updated: 2026-12-05
source: webhooks.md
source_hash: 4f33184b944616d3
translation: machine
---
# Notificări și webhook-uri

Figala vă anunță când ceva necesită atenția dumneavoastră: o implementare (deployment) a eșuat, un domeniu a devenit online, o limită
este aproape atinsă, un backup eșuează. Fiecare eveniment poate fi trimis prin e-mail, către propriul dumneavoastră endpoint ca webhook semnat și în Slack, Discord sau
Telegram. Alegeți pentru fiecare eveniment pe pagina **Notificări** din setările organizației dumneavoastră sau prin
[API](/docs/api).

## Canale

| Canal | Cum se conectează | Ce primiți |
|---|---|---|
| E-mail | mereu activ | un mesaj către fiecare proprietar și administrator cu o adresă verificată |
| Webhook | un URL https al dumneavoastră | un `POST` JSON semnat pentru fiecare eveniment |
| Slack | un URL de tip incoming webhook (`https://hooks.slack.com/services/…`) | un mesaj scurt cu un link |
| Discord | un URL de webhook al canalului (`https://discord.com/api/webhooks/…`) | un mesaj scurt cu un link; mențiunile sunt dezactivate |
| Telegram | un link de unică folosință către botul Figala, într-un chat privat sau într-un grup | un mesaj scurt cu un link |

O organizație poate avea cel mult 10 canale. Un canal nou Slack, Discord sau Telegram primește imediat un mesaj de test.
Destinațiile sunt stocate criptat; panoul de control și API-ul afișează doar host-ul și ultimele patru caractere.

## Evenimente

| Eveniment | Când | E-mail implicit |
|---|---|---|
| `deployment.failed` | un build sau o pornire a eșuat, în orice mediu | da |
| `deployment.succeeded` | o nouă implementare este online în producție | nu |
| `deployment.rolled_back` | un rollback este online în producție | nu |
| `deployment.created` | o implementare a fost pusă în coadă | nu |
| `preview.approval_required` | un pull request dintr-un fork așteaptă aprobarea dumneavoastră | da |
| `job.finished` | un job unic s-a încheiat sau a eșuat | nu |
| `service.crashed` | un serviciu online în producție se repornește în continuu: 3 reporniri în 10 minute sau 4 în 30; `data.restarts` conține numărul și intervalul, `data.exit` ultimul cod de ieșire | da |
| `service.oom` | un serviciu online în producție a rămas fără memorie și a fost repornit; `data.memory.limit_mb` este limita sa, `data.memory.plan_limit_mb` memoria pentru aplicații a proiectului conform planului său, `data.memory.instances` numărul de instanțe în care rulează (acestea împart memoria respectivă) | da |
| `domain.verified` | un domeniu propriu este verificat și certificatul său este în curs de emitere | da |
| `certificate.issued` | un domeniu propriu este online prin HTTPS | da |
| `domain.failed` | configurarea unui domeniu propriu s-a blocat sau înregistrările sale au dispărut | da |
| `domain.down` | un domeniu propriu online a încetat să răspundă (trei verificări consecutive din exterior: nicio conexiune sau un 5xx); o singură dată per întrerupere | da |
| `domain.recovered` | domeniul răspunde din nou după o întrerupere; `data.domain.down_minutes` este durata acesteia | da |
| `certificate.expiring` | certificatul unui domeniu propriu online expiră în cel mult 7 zile (reînnoirea s-a blocat) | da |
| `mail.domain_verified` | un domeniu de trimitere pentru e-mailul aplicației este pregătit | da |
| `mail.domain_failed` | un domeniu de trimitere nu poate trimite (înregistrări dispărute, configurare expirată, pus pe pauză) | da |
| `mail.suspended` | trimiterea e-mailurilor aplicației a fost suspendată (bounce-uri sau reclamații peste prag) | da |
| `quota.warning` | o limită este la 80% | da |
| `quota.reached` | o limită este atinsă | da |
| `project.plan_changed` | un proiect a trecut la alt plan, de exemplu înapoi la planul gratuit când s-a încheiat un contract plătit | da |
| `project.paused` | un proiect gratuit este pus pe pauză după 7 zile fără trafic real | întotdeauna |
| `project.deletion_warning` | un proiect gratuit pus pe pauză va fi șters peste 30 sau peste 7 zile; se pregătește un export nou al datelor sale, care, odată finalizat, poate fi descărcat de pe pagina proiectului timp de 7 zile | întotdeauna |
| `project.deleted` | un proiect gratuit pus pe pauză a fost șters după șase luni | întotdeauna |
| `billing.payment_failed` | o plată a eșuat | întotdeauna |
| `database.backup_failed` | backup-ul continuu al unei baze de date eșuează | da |
| `database.restore_test_failed` | testul lunar de restaurare al unei baze de date a eșuat | da |
| `database.restored` | o restaurare s-a încheiat | nu |
| `security.scan_findings` | verificarea dinaintea implementării a găsit un secret în cod, o vulnerabilitate critică sau un fișier `.env` inclus într-un commit | întotdeauna |
| `maintenance.scheduled` | Figala a anunțat o mentenanță a platformei: planificată cu cel puțin 5 zile înainte, o remediere urgentă de securitate cu un preaviz mai scurt; `data.maintenance` conține titlul, tipul, începutul, sfârșitul și componentele afectate | întotdeauna |
| `maintenance.reminder` | mentenanța anunțată începe peste 24 de ore | întotdeauna |
| `maintenance.canceled` | mentenanța anunțată nu va mai avea loc; `data.maintenance.cancel_reason` spune de ce | întotdeauna |

`service.crashed` și `service.oom` sosesc cel mult o dată pe oră pentru fiecare serviciu și fiecare dintre ele cel mult o dată pe zi pentru aceeași
implementare; nu sunt trimise cât timp serviciul este în curs de implementare, este în repaus sau este oprit. Un crash în timpul unei implementări sosește ca `deployment.failed`.

E-mailul nu poate fi dezactivat pentru `billing.payment_failed`, `security.scan_findings`, evenimentele proiectelor gratuite
(`project.paused`, `project.deletion_warning`, `project.deleted`) și mentenanța platformei (`maintenance.*`; starea
curentă și fiecare incident se găsesc pe https://status.getfigala.com). Un canal nou de tip webhook, Slack, Discord sau Telegram primește
implementările eșuate și cele online, crash-urile și repornirile din cauza lipsei de memorie în producție, previzualizările care așteaptă aprobare,
domeniile, evenimentele proiectelor gratuite, backup-urile și testele de restaurare eșuate, constatările de securitate și mentenanța platformei; puteți modifica acest lucru pentru fiecare
eveniment.

## Cererea webhook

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

- `id` este același la fiecare reîncercare a aceluiași eveniment: procesați fiecare `id` o singură dată.
- `ping` este evenimentul de test (de la **Trimite test** de pe pagină sau prin `POST /v1/webhooks/{id}/test`).
- Răspundeți cu orice `2xx` în cel mult 10 secunde. Redirecționările nu sunt urmate.

## Verificați semnătura

Secretul de semnare (`fgl_whsec_…`) este afișat o singură dată, când creați webhook-ul sau îi rotiți secretul. Semnătura este
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Calculați-o pe corpul brut al cererii, înainte de a parsa JSON-ul, și respingeți un
`t` aflat la mai mult de 5 minute față de ceasul dumneavoastră.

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

După o rotire a secretului, fiecare cerere conține două valori `v1` timp de 24 de ore, una cu secretul nou și una cu
secretul anterior, astfel încât puteți face trecerea fără să pierdeți vreun eveniment.

## Reîncercări

O livrare care nu primește un `2xx` este reîncercată la aproximativ 1 minut, 5 minute, 30 de minute, 2 ore, 6 ore, 12 ore
și 24 de ore după eveniment (8 încercări). Un `429` cu `Retry-After` este respectat. După 10 livrări eșuate consecutiv,
canalul este dezactivat, iar proprietarii primesc un e-mail; reactivați-l de pe pagină. Canalele Slack și Discord sunt
dezactivate imediat când destinația nu mai există (canalul a fost arhivat sau webhook-ul a fost șters), iar cele Telegram când botul
a fost blocat sau eliminat din grup. Ultimele 50 de livrări ale unui canal, cu codul de răspuns, se găsesc pe pagină
și la `GET /v1/notification-channels/{id}/deliveries`; o livrare eșuată poate fi trimisă din nou.

## Adrese webhook

URL-ul trebuie să înceapă cu `https://`, să nu conțină nume de utilizator sau parolă, să folosească portul 443 sau 1024-65535 și să se rezolve doar la adrese
publice. Acest lucru este verificat când adăugați webhook-ul și din nou înaintea fiecărei cereri, iar cererea este trimisă către
adresa care a fost verificată.

## Conectați Slack, Discord sau Telegram

- **Slack:** în Slack, creați un incoming webhook pentru canal (o aplicație cu Incoming Webhooks activat), copiați
  URL-ul acestuia și lipiți-l pe pagină la **Slack**.
- **Discord:** în setările canalului, **Integrări**, **Webhook-uri**, creați un webhook, copiați URL-ul acestuia și lipiți-l la
  **Discord**.
- **Telegram:** alegeți **Conectare** la **Telegram**. Linkul deschide botul Figala; apăsați **Start** (sau alegeți un grup în care
  să adăugați botul). Linkul este valabil 30 de minute și funcționează o singură dată.
