---
description: Notificări de la Figala prin e-mail, webhook, Slack, Discord și Telegram: evenimentele, cererea webhook semnată și modul de verificare a acesteia, reîncercări timp de 24 de ore și modul de conectare a fiecărui canal.
nav: Notificări și webhook-uri
updated: 2026-12-23
source: webhooks.md
source_hash: 1c53cdead4126fec
translation: machine
---
# Notificări și webhook-uri

Figala vă anunță când ceva necesită atenția dumneavoastră: o implementare (deployment) a eșuat, un domeniu a ajuns online, o limită este aproape atinsă, un
backup eșuează. Fiecare eveniment poate fi trimis prin e-mail, către propriul dumneavoastră endpoint ca webhook semnat și către Slack, Discord sau
Telegram. Alegeți pentru fiecare eveniment în pagina **Notifications** din setările organizației dumneavoastră sau prin
[API](/docs/api).

## Canale

| Canal | Cum se conectează | Ce sosește |
|---|---|---|
| E-mail | întotdeauna activ | un mesaj către fiecare proprietar și administrator cu o adresă verificată |
| Webhook | un URL https al dumneavoastră | un `POST` JSON semnat pentru fiecare eveniment |
| Slack | un URL de webhook de intrare (`https://hooks.slack.com/services/…`) | un mesaj scurt cu un link |
| Discord | un URL de webhook al canalului (`https://discord.com/api/webhooks/…`) | un mesaj scurt cu un link; mențiunile sunt dezactivate |
| Telegram | un link de unică folosință către botul Figala, într-o conversație privată sau într-un grup | un mesaj scurt cu un link |

O organizație poate avea cel mult 10 canale. Un canal nou de Slack, Discord sau Telegram primește imediat un mesaj de test.
Destinațiile sunt stocate criptat; panoul de control și API-ul afișează numai gazda și ultimele patru caractere.

## Evenimente

| Eveniment | Când | E-mail în mod implicit |
|---|---|---|
| `deployment.failed` | un build sau o pornire a eșuat, în orice mediu | da |
| `deployment.succeeded` | o nouă implementare (deployment) este online în producție | nu |
| `deployment.rolled_back` | un rollback este online în producție | nu |
| `deployment.created` | o implementare (deployment) a fost pusă în coadă | nu |
| `preview.approval_required` | un pull request dintr-un fork așteaptă aprobarea dumneavoastră | da |
| `job.finished` | un job unic s-a încheiat sau a eșuat | nu |
| `service.crashed` | un serviciu online în producție repornește continuu: 3 reporniri în 10 minute sau 4 în 30; `data.restarts` conține numărul și intervalul, `data.exit` ultimul cod de ieșire | da |
| `service.oom` | un serviciu online în producție a rămas fără memorie și a fost repornit; `data.memory.limit_mb` este limita sa, `data.memory.plan_limit_mb` memoria pentru aplicații a proiectului conform planului său, `data.memory.instances` numărul de instanțe în care rulează (acestea împart memoria respectivă) | da |
| `service.down` | o aplicație online a unui proiect plătit nu mai răspunde la adresa sa `figala.app` (trei verificări la rând din exterior: nicio conexiune sau un 5xx); o dată per întrerupere | da |
| `service.recovered` | aplicația răspunde din nou după o întrerupere; `data.outage.down_minutes` este durata | da |
| `service.errors` | multe cereri către o aplicație online a unui proiect plătit se încheie cu o eroare de server: cel puțin 10 răspunsuri cu un 5xx în 5 minute și cel puțin 20% din total; `data.errors` conține numărul acestora, numărul de cereri și procentul | da |
| `domain.verified` | un domeniu propriu este verificat și certificatul său este în curs de emitere | da |
| `certificate.issued` | un domeniu propriu este online prin HTTPS | da |
| `domain.failed` | configurarea unui domeniu propriu este blocată sau înregistrările sale au dispărut | da |
| `domain.down` | un domeniu propriu online nu mai răspunde (trei verificări la rând din exterior: nicio conexiune sau un 5xx); o dată per întrerupere | da |
| `domain.recovered` | domeniul răspunde din nou după o întrerupere; `data.domain.down_minutes` este durata | da |
| `certificate.expiring` | certificatul unui domeniu propriu online expiră în 7 zile (reînnoirea este blocată) | da |
| `mail.domain_verified` | un domeniu de trimitere pentru e-mailul aplicației este pregătit | da |
| `mail.domain_failed` | un domeniu de trimitere nu poate trimite (înregistrări dispărute, configurare expirată, suspendat temporar) | da |
| `mail.suspended` | trimiterea e-mailului aplicației a fost suspendată sau adresa partajată a fost închisă pentru proiect (respingeri sau reclamații peste prag) | da |
| `quota.warning` | o limită este la 80% | da |
| `quota.reached` | o limită este atinsă | da |
| `project.plan_changed` | un proiect a trecut la alt plan, de exemplu înapoi la planul gratuit la încheierea unui contract plătit | da |
| `project.paused` | un proiect gratuit este suspendat după 7 zile fără trafic real | întotdeauna |
| `project.deletion_warning` | un proiect gratuit suspendat va fi șters în 30 sau în 7 zile; un export nou al datelor sale este în curs de pregătire și, odată finalizat, poate fi descărcat din pagina proiectului timp de 7 zile | întotdeauna |
| `project.deleted` | un proiect gratuit suspendat a fost șters după șase luni | întotdeauna |
| `billing.payment_failed` | o plată a eșuat | întotdeauna |
| `database.backup_failed` | backupul continuu al unei baze de date eșuează | da |
| `database.restore_test_failed` | testul lunar de restaurare a unei baze de date a eșuat | da |
| `database.restored` | o restaurare s-a încheiat | nu |
| `security.scan_findings` | verificarea dinaintea implementării (deploy) a găsit un secret în cod, o vulnerabilitate critică sau un fișier `.env` inclus într-un commit | întotdeauna |
| `maintenance.scheduled` | Figala a anunțat lucrări de mentenanță a platformei: cele planificate cu cel puțin 5 zile înainte, o remediere urgentă de securitate cu un preaviz mai scurt; `data.maintenance` conține titlul, tipul, începutul, sfârșitul și componentele afectate | întotdeauna |
| `maintenance.reminder` | mentenanța anunțată începe în 24 de ore | întotdeauna |
| `maintenance.canceled` | mentenanța anunțată nu va mai avea loc; `data.maintenance.cancel_reason` indică motivul | întotdeauna |

`service.crashed`, `service.oom` și `service.errors` sosesc cel mult o dată pe oră per serviciu, iar fiecare dintre ele cel mult o dată
pe zi pentru aceeași implementare (deployment); nu se trimit cât timp serviciul este în curs de implementare (deploy), este în repaus sau este oprit. O oprire neașteptată în timpul unei implementări (deploy) sosește ca
`deployment.failed`.

Verificarea disponibilității constă într-un `GET /` pe minut de pe o mașină din Helsinki, din afara platformei. O aplicație cu un domeniu propriu online este
verificată pe acel domeniu (`domain.down`, `domain.recovered`), orice altă aplicație a unui proiect plătit la adresa sa `figala.app`. Orice
răspuns sub 500 este considerat funcțional, inclusiv o pagină de autentificare sau un 404. Aplicațiile proiectelor gratuite nu sunt verificate: cererile le-ar
împiedica să intre în repaus.

E-mailul nu poate fi dezactivat pentru `billing.payment_failed`, `security.scan_findings`, evenimentele proiectelor gratuite
(`project.paused`, `project.deletion_warning`, `project.deleted`) și mentenanța platformei (`maintenance.*`; starea în timp real
și toate incidentele se găsesc la https://status.getfigala.com). Un canal nou de webhook, Slack, Discord sau Telegram primește
implementările (deployments) eșuate și cele ajunse online, întreruperile, erorile de server, opririle neașteptate și repornirile din lipsă de memorie în producție, previzualizările care așteaptă aprobarea,
domeniile, evenimentele proiectelor gratuite, backupurile și testele de restaurare eșuate, constatările de securitate și mentenanța platformei; puteți modifica acest lucru pentru fiecare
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
- `ping` este evenimentul de test (din **Send test** în pagină sau prin `POST /v1/webhooks/{id}/test`).
- Răspundeți cu orice `2xx` în cel mult 10 secunde. Redirecționările nu sunt urmate.

## Verificarea semnăturii

Secretul de semnare (`fgl_whsec_…`) este afișat o singură dată, când creați webhook-ul sau când îi rotiți secretul. Semnătura este
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Calculați-o pe corpul brut al cererii, înainte de parsarea JSON-ului, și respingeți un
`t` aflat la mai mult de 5 minute de ceasul dumneavoastră.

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

După rotirea unui secret, fiecare cerere conține două valori `v1` timp de 24 de ore, una cu secretul nou și una cu
cel anterior, astfel încât puteți face trecerea fără a pierde vreun eveniment.

## Reîncercări

O livrare care nu primește un `2xx` este reîncercată la aproximativ 1 minut, 5 minute, 30 de minute, 2 ore, 6 ore, 12 ore
și 24 de ore după eveniment (8 încercări). Un `429` cu `Retry-After` este respectat. După 10 livrări eșuate la rând,
canalul este dezactivat, iar proprietarii primesc un e-mail; reactivați-l din pagină. Canalele Slack și Discord sunt
dezactivate imediat când destinația nu mai există (canalul a fost arhivat sau webhook-ul a fost șters), iar cele Telegram când botul
a fost blocat sau eliminat din grup. Ultimele 50 de livrări ale unui canal, împreună cu codul de răspuns, se găsesc în pagină
și la `GET /v1/notification-channels/{id}/deliveries`; o livrare eșuată poate fi trimisă din nou.

## Adresele webhook

URL-ul trebuie să înceapă cu `https://`, să nu conțină nume de utilizator sau parolă, să folosească portul 443 sau 1024-65535 și să se rezolve numai la adrese
publice. Acest lucru este verificat când adăugați webhook-ul și din nou înaintea fiecărei cereri, iar cererea este trimisă la
adresa care a fost verificată.

## Conectarea Slack, Discord sau Telegram

- **Slack:** în Slack, creați un webhook de intrare pentru canal (o aplicație cu Incoming Webhooks activat), copiați
  URL-ul acestuia și lipiți-l în pagină la **Slack**.
- **Discord:** în setările canalului, la **Integrations**, **Webhooks**, creați un webhook, copiați URL-ul acestuia și lipiți-l la
  **Discord**.
- **Telegram:** alegeți **Connect** la **Telegram**. Linkul deschide botul Figala; apăsați **Start** (sau alegeți un grup în care
  să adăugați botul). Linkul este valabil 30 de minute și funcționează o singură dată.
