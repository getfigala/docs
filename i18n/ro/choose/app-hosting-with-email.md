---
description: Ce platforme de găzduire a aplicațiilor pot trimite e-mailurile aplicației dumneavoastră (linkuri de autentificare, chitanțe), cât costă și care dintre ele blochează porturile SMTP 25, 465 și 587.
nav: Găzduire care trimite e-mailuri
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: 13ae849d9fe97449
translation: machine
---
# Găzduire de aplicații care poate trimite e-mailuri

**Răspuns scurt.** Majoritatea platformelor pentru aplicații nu trimit e-mailuri, iar câteva blochează porturile SMTP, astfel încât aplicația dumneavoastră are nevoie de un al doilea furnizor, cu
un API HTTP. La Figala și Upsun, e-mailul trimis din aplicație face parte din plan. Nodion și Scaleway au propriul serviciu, cu preț per
mesaj, Cloudflare include 3,000 de mesaje în Workers Paid, iar Heroku și Clever Cloud îl oferă ca supliment.

Această pagină este scrisă de Figala. Informațiile despre celelalte platforme provin din propriile lor pagini, citite la 23 decembrie 2026 și enumerate
la [Surse](sources.md#hosting-that-sends-email). Pagina se referă la e-mailul **tranzacțional**: un link de autentificare, o chitanță, o notificare. Newsletterele necesită un
serviciu de newsletter pe orice platformă.

## Este e-mailul inclus în plan?

| Platformă | E-mail din aplicație | Preț |
|---|---|---|
| **Figala** | în fiecare plan, prin SMTP, de pe domeniul dumneavoastră în planurile plătite | 200 de mesaje pe lună în Free, 2,500 în Pro, 5,000 în Business |
| **Upsun** | în plan, un releu prin SendGrid; fără garanție de livrare | inclus |
| **Nodion** | propriul releu SMTP | 0.00025 € per mesaj livrat |
| **Scaleway** | propriul serviciu, un produs separat | 300 de mesaje gratuite, apoi 0.25 € per 1,000 |
| **Cloudflare** | propriul serviciu, cu Workers Paid, printr-un API sau SMTP | 3,000 pe lună incluse, apoi $0.35 per 1,000 |
| **Clever Cloud** | un supliment (MailPace) | în funcție de dimensiunea suplimentului |
| **Heroku** | suplimente ale altor companii | stabilit de fiecare companie |
| **Scalingo**, **Hostim.dev** | nu, precizează ele însele acest lucru | |
| **Pethost** | nu este inclus; indică porturile care funcționează cu un alt furnizor | |

Pentru Render, Railway, Vercel, Fly.io, Sliplane, Northflank și Zerops nu am găsit în documentația lor niciun serviciu propriu
de e-mail.

## Ce platforme blochează SMTP

Dacă frameworkul dumneavoastră trimite prin SMTP, verificați mai întâi acest aspect: aplicația funcționează pe calculatorul dumneavoastră, iar pe server conexiunea
expiră.

| Platformă | Portul 25 | Portul 465 | Portul 587 |
|---|---|---|---|
| **Figala** | închis | închis către alte servere, deschis către propriul `smtp.figala.app` | închis |
| **DigitalOcean App Platform** | închis | închis | închis |
| **Pethost** | închis | închis | închis; 2525 și 2587 funcționează |
| **Railway** în Free, Trial și Hobby | închis | închis | închis; deschis începând cu Pro |
| **Render** pentru serviciile web gratuite | închis | închis | închis; pentru cele plătite, doar 25 este închis |
| **Scaleway** Serverless Containers | închis | închis | nu figurează în lista porturilor închise |
| **Zerops** | închis | închis | deschis |
| **Vercel**, **Upsun** | închis | deschis | deschis |
| **Scalingo**, **Koyeb** | închis | nedocumentat | portul recomandat |
| **Heroku** | închis în Common Runtime | nedocumentat | nedocumentat |

Pentru Clever Cloud, Sliplane, Northflank, Nodion, Hostim.dev și Fly.io nu am găsit nicio listă a porturilor închise.

Platformele închid aceste porturi deoarece o singură aplicație compromisă care trimite spam distruge reputația adresei tuturor celor de pe același server.

## Trimiterea de e-mailuri din aplicația dumneavoastră pe Figala

```toml
[mail]
smtp = true
domains = ["example.com"]
```

După următoarea implementare (deployment), fiecare serviciu are `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` și
`SMTP_FROM`. Orice bibliotecă ce folosește SMTP funcționează cu ele:

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Pentru domeniul dumneavoastră propriu, adăugați trei înregistrări `CNAME`; Figala semnează mesajele cu DKIM și gestionează mesajele returnate (bounce). Căsuța dumneavoastră poștală de la Google
sau Microsoft nu se modifică. Până când domeniul devine activ, planul gratuit trimite de la o adresă din `apps.figala.app`, iar un plan
plătit trimite mesaje de test echipei dumneavoastră. Toate celelalte informații se află în [E-mailul aplicației](../email.md).

Și agentul dumneavoastră poate face acest lucru:

<!-- prompt -->

> Activează e-mailul pentru această aplicație pe Figala, trimite mesajul de resetare a parolei de pe example.com și spune-mi ce înregistrări DNS trebuie să adaug.

<!-- /prompt -->

## Când este mai potrivit un furnizor de e-mail separat

- **Mai mult de aproximativ 15,000 de mesaje pe lună** sau o adresă IP dedicată.
- **Newslettere și marketing.** Figala refuză trimiterea în masă: dacă un mesaj este trimis către multe adrese, trimiterea se oprește.
- **Primirea de e-mailuri.** Figala nu primește mesaje pentru aplicația dumneavoastră.
- **Celelalte aplicații ale dumneavoastră trimit deja prin același furnizor.** Folosiți API-ul HTTP al acestuia pe Figala; comunicarea se face prin portul 443, care este
  deschis.

## Întrebări

### Am nevoie de SPF, DKIM și DMARC?

Da, pe orice platformă. Fără ele, mesajul ajunge în dosarul de spam. Pe Figala, cele trei înregistrări `CNAME` conțin SPF și
DKIM, iar noi afișăm o înregistrare DMARC dacă domeniul dumneavoastră nu are una.

### Ce se întâmplă peste limita lunară?

Pe Figala primiți o notificare la 80%. La 100%, serverul refuză mesajele noi cu o eroare clară până în luna următoare sau până când cumpărați un
pachet de 10,000. Nu există nicio taxare automată.

### Pot vedea dacă un mesaj a ajuns?

`figala mail log --recipient anna@example.org` arată ce s-a întâmplat cu fiecare mesaj. O adresă de la care mesajul a fost returnat (bounce) este adăugată pe o
listă de suprimare, astfel încât domeniul dumneavoastră își păstrează reputația.
