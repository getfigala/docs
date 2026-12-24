---
description: E-mail tranzacțional din aplicația dumneavoastră pe Figala: activarea, variabilele SMTP, domeniul de trimitere cu trei înregistrări CNAME și DMARC, limitele lunare, mesajele respinse și jurnalul.
nav: E-mailul aplicației
updated: 2026-12-24
source: email.md
source_hash: fed3fb6da50cbfce
translation: machine
---
# E-mailul aplicației

Aplicația dumneavoastră poate trimite e-mailuri tranzacționale (confirmări de înregistrare, resetări de parolă, chitanțe, notificări) de pe propriul
domeniu, prin SMTP. Figala preia mesajul, îl păstrează până când este livrat și înregistrează mesajele respinse și reclamațiile. Nu
există căsuțe poștale, redirecționare sau buletine informative: e-mailul aplicației este destinat mesajelor pe care o persoană le primește pentru că a făcut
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
| `SMTP_FROM` | `noreply@<your domain>` după ce un domeniu de trimitere este activ; până atunci, adresa partajată, `<name>@apps.figala.app` |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Faceți referire la ele în `figala.toml` sub forma `${{mail.SMTP_URL}}`. Datele de autentificare funcționează numai din mediul propriu al
serviciului respectiv; o aplicație aflată în altă parte nu le poate folosi.

## Domeniul dumneavoastră de trimitere

Expeditorul (`From`, precum și cel din plicul SMTP) trebuie să fie pe un domeniu de trimitere al proiectului sau pe un subdomeniu al acestuia. Adăugați domeniul rădăcină
(`example.com`); Figala oferă trei înregistrări `CNAME` și o înregistrare `DMARC` dacă domeniul nu are niciuna:

| Tip | Nume | Indică spre |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | un nume sub `dk.figala.app` (din rezultatul afișat) |
| `CNAME` | `ahasend2._domainkey.example.com` | un nume sub `dk.figala.app` (din rezultatul afișat) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (mesajele respinse se întorc aici) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, numai dacă nu aveți încă DMARC (înăsprirea politicii rămâne la alegerea dumneavoastră) |

Rezultatul afișat indică furnizorul dumneavoastră de DNS, conține un link către pagina sa de DNS și prezintă numele înregistrărilor în forma cerută de acea pagină
([Domenii proprii](domains.md) oferă mai multe detalii). La Cloudflare, lăsați aceste înregistrări `CNAME` pe DNS only (norul gri).

E-mailul dumneavoastră existent (MX, SPF-ul furnizorului de căsuțe poștale) nu se modifică. `figala mail domains status example.com` (sau
`mail_dns_status`) arată fiecare înregistrare împreună cu răspunsul actual al DNS.

## Înainte ca domeniul dumneavoastră să fie activ

Aplicația trimite de la adresa partajată `<name>@apps.figala.app`, unde `<name>` este adresa figala.app a proiectului, către orice
destinatar. Răspunsurile ajung la proprietarul proiectului, cu excepția cazului în care aplicația își setează propriul `Reply-To`. Regulile acestei adrese sunt aceleași
pentru toate planurile:

- cel mult **50 de mesaje pe zi și 200 pe lună** per proiect;
- o singură reclamație de spam sau trei mesaje respinse în 30 de zile închid adresa pentru proiect, deoarece toate aplicațiile de pe această adresă îi împart
  reputația. Pe un plan plătit, domeniul propriu continuă să trimită; pe planul gratuit, trimiterea se oprește până când analizăm situația.

Pe planul gratuit, acesta este singurul expeditor: un domeniu de trimitere propriu necesită un plan plătit. Pe un plan plătit, după ce domeniul dumneavoastră este
activ, **implementați din nou (deploy)**: implementarea (deployment) pune noua adresă în `SMTP_FROM`. Până atunci, aplicația care rulează poate trimite în continuare
de la adresa partajată.

## Limite

- **Pe lună**, în funcție de plan: gratuit 200 (cel mult 50 pe zi), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  de mesaje; mai multe în pachete de 10,000 (nu pe planul gratuit). La 80% primiți o notificare; la 100% serverul refuză mesajele noi (`550 [mail.quota]`) până în luna
  următoare sau până la achiziționarea unui pachet. De la adresa partajată, cel mult 200 dintre acestea.
- **În primele 14 zile ale unui proiect nou**: cel mult 100 de mesaje pe zi pe un plan plătit (planul gratuit rămâne la 50 pe zi). După aceea
  nu există o limită zilnică: contează cea lunară, iar într-o oră se trimite cel mult un sfert din aceasta (`451` peste acest prag).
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

Serverele nu permit conexiuni de ieșire către internet pe porturile 25, 465 și 587. Pentru a trimite printr-un alt
furnizor (de exemplu, un serviciu de buletine informative), folosiți API-ul HTTP al acestuia.
