---
description: Ce platforme de găzduire a aplicațiilor pot trimite e-mailurile aplicației dumneavoastră (linkuri de autentificare, chitanțe), cât costă și care dintre ele blochează porturile SMTP 25, 465 și 587.
nav: Găzduire care trimite e-mailuri
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: dd3c73349aa08f5b
translation: machine
---
# Găzduire de aplicații care poate trimite e-mailuri

**Răspuns scurt.** Majoritatea platformelor de aplicații nu trimit e-mailuri, iar mai multe dintre ele blochează porturile SMTP, astfel încât aplicația dumneavoastră are nevoie de un al doilea furnizor, cu
un API HTTP. E-mailul din aplicație face parte din plan la Figala și Upsun. Nodion și Scaleway au propriul serviciu, cu un preț pe
mesaj, Cloudflare include 3,000 de mesaje în Workers Paid, iar Heroku și Clever Cloud îl oferă ca supliment.

Această pagină este scrisă de Figala. Informațiile despre ceilalți provin din propriile lor pagini, citite la 23 decembrie 2026 și enumerate
la [Surse](sources.md#hosting-that-sends-email). Pagina se referă la e-mailurile **tranzacționale**: un link de autentificare, o chitanță, o notificare. Buletinele informative necesită un
serviciu de buletine informative pe orice platformă.

## Este e-mailul inclus în plan?

| Platformă | E-mail din aplicație | Preț |
|---|---|---|
| **Figala** | în fiecare plan, prin SMTP, de pe propriul domeniu în planurile cu plată | 200 de mesaje pe lună în Free, 2,500 în Pro, 5,000 în Business |
| **Upsun** | în plan, un releu prin SendGrid; fără garanția livrării | inclus |
| **Nodion** | propriul releu SMTP | 0.00025 € pe mesaj livrat |
| **Scaleway** | propriul serviciu, un produs separat | 300 de mesaje gratuite, apoi 0.25 € la 1,000 |
| **Cloudflare** | propriul serviciu, cu Workers Paid, printr-un API sau prin SMTP | 3,000 pe lună incluse, apoi $0.35 la 1,000 |
| **Clever Cloud** | un supliment (MailPace) | în funcție de dimensiunea suplimentului |
| **Heroku** | suplimente ale altor companii | stabilit de fiecare companie |
| **Scalingo**, **Hostim.dev** | nu, o precizează chiar ele | |
| **Pethost** | nu este inclus; indică porturile care funcționează cu un alt furnizor | |

Pentru Render, Railway, Vercel, Fly.io, Sliplane, Northflank și Zerops nu am găsit în documentația lor niciun serviciu propriu
de e-mail.

## Ce platforme blochează SMTP

Dacă frameworkul dumneavoastră trimite prin SMTP, verificați mai întâi acest aspect: aplicația funcționează pe calculatorul dumneavoastră, iar pe server conexiunea
expiră.

| Platformă | Portul 25 | Portul 465 | Portul 587 |
|---|---|---|---|
| **Figala** | închis | închis către alții, deschis către propriul `smtp.figala.app` | închis |
| **DigitalOcean App Platform** | închis | închis | închis |
| **Pethost** | închis | închis | închis; 2525 și 2587 funcționează |
| **Railway** în Free, Trial și Hobby | închis | închis | închis; deschis începând cu Pro |
| **Render** la serviciile web gratuite | închis | închis | închis; la cele cu plată este închis doar 25 |
| **Scaleway** Serverless Containers | închis | închis | nu apare în lista celor închise |
| **Zerops** | închis | închis | deschis |
| **Vercel**, **Upsun** | închis | deschis | deschis |
| **Scalingo**, **Koyeb** | închis | nedocumentat | portul recomandat |
| **Heroku** | închis în Common Runtime | nedocumentat | nedocumentat |

Pentru Clever Cloud, Sliplane, Northflank, Nodion, Hostim.dev și Fly.io nu am găsit nicio listă a porturilor închise.

Platformele închid aceste porturi deoarece o singură aplicație compromisă care trimite spam strică adresa tuturor celor de pe același server.

## Trimiterea e-mailurilor din aplicația dumneavoastră pe Figala

```toml
[mail]
smtp = true
domains = ["example.com"]
```

După următoarea implementare (deployment), fiecare serviciu are `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` și
`SMTP_FROM`. Orice bibliotecă compatibilă cu SMTP funcționează cu acestea:

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Pentru domeniul propriu, adăugați trei înregistrări `CNAME`; Figala semnează mesajele cu DKIM și gestionează mesajele returnate (bounce). Căsuța dumneavoastră poștală de la Google
sau Microsoft nu se modifică. Până când domeniul devine activ, aplicația trimite de la o adresă din `apps.figala.app`, cel mult 50
de mesaje pe zi și 200 pe lună. Toate celelalte informații se găsesc la [E-mailul aplicației](../email.md).

Și agentul dumneavoastră poate face acest lucru:

<!-- prompt -->

> Activează e-mailul pentru această aplicație pe Figala, trimite mesajul de resetare a parolei de pe example.com și spune-mi ce înregistrări DNS trebuie să adaug.

<!-- /prompt -->

## Când este mai potrivit un furnizor de e-mail separat

- **Peste aproximativ 15,000 de mesaje pe lună** sau o adresă IP dedicată.
- **Buletine informative și marketing.** Figala refuză trimiterea în masă: dacă un mesaj ajunge la multe adrese, trimiterea se oprește.
- **Primirea e-mailurilor.** Figala nu primește mesaje pentru aplicația dumneavoastră.
- **Celelalte aplicații ale dumneavoastră trimit deja prin același furnizor.** Folosiți API-ul HTTP al acestuia pe Figala; acesta trece prin portul 443, care este
  deschis.

## Întrebări

### Am nevoie de SPF, DKIM și DMARC?

Da, pe orice platformă. Fără ele, mesajul ajunge în dosarul de spam. Pe Figala, cele trei înregistrări `CNAME` conțin SPF și
DKIM, iar dacă domeniul dumneavoastră nu are o înregistrare DMARC, vă afișăm una.

### Ce se întâmplă peste limita lunară?

Pe Figala primiți o notificare la 80%. La 100%, serverul refuză mesajele noi cu o eroare clară până în luna următoare sau până când cumpărați un
pachet de 10,000. Nu există nicio taxare automată.

### Pot vedea dacă un mesaj a ajuns?

`figala mail log --recipient anna@example.org` arată ce s-a întâmplat cu fiecare mesaj. O adresă de la care mesajul s-a întors (bounce) este trecută pe o
listă de suprimare, astfel încât domeniul dumneavoastră își păstrează reputația.
