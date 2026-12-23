---
description: E-mail tranzacțional trimis din aplicația dumneavoastră pe Figala: activarea, variabilele SMTP, domeniul de trimitere cu trei înregistrări CNAME și DMARC, limitele lunare, mesajele respinse și jurnalul.
nav: E-mailul aplicației
updated: 2026-12-23
source: email.md
source_hash: d0e09d7578c55a34
translation: machine
---
# E-mailul aplicației

Aplicația dumneavoastră poate trimite e-mailuri tranzacționale (confirmări de înregistrare, resetări de parolă, chitanțe, notificări) de pe propriul
domeniu, prin SMTP. Figala preia mesajul, îl păstrează până când este livrat și înregistrează mesajele respinse (bounce) și reclamațiile. Nu
există căsuțe poștale, redirecționare sau newslettere: e-mailul aplicației este destinat mesajelor pe care o persoană le primește pentru că a făcut
ceva în aplicația dumneavoastră.

## Activarea

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Sau `figala mail enable` și `figala mail domains add example.com`; cu MCP: `mail_setup`. Fiecare serviciu al proiectului
primește apoi propriile date de autentificare SMTP prin aceste variabile:

| Variabilă | Valoare |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS de la primul octet) |
| `SMTP_USER`, `SMTP_PASSWORD` | datele de autentificare ale serviciului |
| `SMTP_FROM` | `noreply@<your domain>` după ce un domeniu de trimitere este activ; până atunci, pe planul gratuit `<name>@apps.figala.app`, pe un plan plătit expeditorul de test |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Faceți referire la ele în `figala.toml` prin `${{mail.SMTP_URL}}`. Datele de autentificare funcționează numai din mediul propriu al
serviciului respectiv; o aplicație aflată în altă parte nu le poate folosi.

## Domeniul dumneavoastră de trimitere

Expeditorul (`From`, precum și cel din plicul mesajului) trebuie să fie pe un domeniu de trimitere al proiectului sau pe un subdomeniu al acestuia. Adăugați domeniul rădăcină
(`example.com`); Figala vă oferă trei înregistrări `CNAME` și o înregistrare `DMARC`, dacă domeniul nu are una:

| Tip | Nume | Indică spre |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | un nume sub `dk.figala.app` (din rezultatul comenzii) |
| `CNAME` | `ahasend2._domainkey.example.com` | un nume sub `dk.figala.app` (din rezultatul comenzii) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (mesajele respinse se întorc aici) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, numai dacă nu aveți încă DMARC (înăsprirea politicii rămâne la alegerea dumneavoastră) |

E-mailul dumneavoastră existent (MX, SPF ale furnizorului de căsuțe poștale) nu se modifică. `figala mail domains status example.com` (sau
`mail_dns_status`) afișează fiecare înregistrare împreună cu răspunsul actual din DNS.

Până când un domeniu devine activ:

- **Pe planul gratuit** nu există un domeniu de trimitere propriu (un domeniu propriu necesită un plan plătit). Aplicația trimite de la
  `<name>@apps.figala.app`, unde `<name>` este adresa figala.app a proiectului, către orice destinatar. Răspunsurile ajung la
  proprietarul proiectului, cu excepția cazului în care aplicația setează propriul `Reply-To`.
- **Pe un plan plătit** aplicația poate trimite mesaje de test de la `<project>@sandbox.figala.dev`, numai către adresele verificate
  ale echipei proiectului (50 pe zi per proiect).

## Limite

- **Pe lună**, în funcție de plan: gratuit 200 (cel mult 50 pe zi), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  de mesaje; mai multe, în pachete de 10,000 (nu și pe planul gratuit). La 80% primiți o notificare; la 100% serverul refuză mesajele noi (`550 [mail.quota]`) până în luna
  următoare sau până la adăugarea unui pachet.
- **În primele 14 zile ale unui proiect nou**: cel mult 100 de mesaje pe zi pe un plan plătit (planul gratuit rămâne la 50 pe zi).
- **Un singur destinatar per mesaj**, cel mult 10 MB.
- **Trimiterea în masă este refuzată.** Dacă același mesaj ajunge la multe adrese diferite în decurs de o oră (20 pentru un proiect
  nou), trimiterea se oprește pentru proiect: așa arată un formular de contact deturnat.
- Un refuz temporar este `451`: reîncercați mai târziu, așa cum fac clienții SMTP în mod automat.

## Mesaje respinse, reclamații și jurnalul

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

O respingere definitivă (hard bounce) sau o reclamație de spam adaugă adresa pe lista de suprimare a proiectului: mesajele către aceasta sunt refuzate cu
`550`, astfel încât reputația dumneavoastră de expeditor să rămână bună. Dacă adresa funcționează din nou, eliminați-o cu
`figala mail suppressions remove <address>`. Cu MCP: `mail_log`, `mail_suppressions`.

## SMTP de ieșire către alți furnizori

Serverele nu permit conexiuni de ieșire către internet pe porturile 25, 465 și 587. Pentru a trimite prin alt
furnizor (un serviciu de newslettere, de exemplu), folosiți API-ul HTTP al acestuia.
