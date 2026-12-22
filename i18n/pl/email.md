---
description: E-maile transakcyjne z twojej aplikacji w Figala: włączanie, zmienne SMTP, domena nadawcy z trzema rekordami CNAME i DMARC, miesięczne limity, odbicia i log.
nav: E-mail aplikacji
updated: 2026-12-05
source: email.md
source_hash: 523119124e08dc2e
translation: machine
---
# E-mail aplikacji

Twoja aplikacja może wysyłać e-maile transakcyjne (potwierdzenia rejestracji, resetowanie haseł, rachunki, powiadomienia)
z twojej własnej domeny przez SMTP. Figala przyjmuje wiadomość, przechowuje ją do momentu doręczenia i rejestruje odbicia
oraz skargi. Nie ma skrzynek pocztowych, przekierowań ani newsletterów: e-mail aplikacji służy do wiadomości, które
otrzymuje jedna osoba, ponieważ zrobiła coś w twojej aplikacji.

## Włączanie

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Możesz też użyć `figala mail enable` i `figala mail domains add example.com`; przez MCP: `mail_setup`. Każda usługa projektu
dostaje wtedy własne dane uwierzytelniające SMTP w tych zmiennych:

| Zmienna | Wartość |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS od pierwszego bajtu) |
| `SMTP_USER`, `SMTP_PASSWORD` | dane uwierzytelniające usługi |
| `SMTP_FROM` | `noreply@<your domain>`, gdy domena nadawcy jest aktywna; wcześniej w planie darmowym `<name>@apps.figala.app`, w płatnym planie nadawca testowy |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

W `figala.toml` odwołujesz się do nich jako `${{mail.SMTP_URL}}`. Dane uwierzytelniające działają tylko z własnego
środowiska danej usługi; aplikacja działająca gdzie indziej nie może ich użyć.

## Twoja domena nadawcy

Nadawca (`From` oraz koperta) musi należeć do domeny nadawcy projektu albo do jej subdomeny. Dodaj domenę główną
(`example.com`); Figala poda trzy rekordy `CNAME` oraz rekord `DMARC`, jeśli domena go nie ma:

| Typ | Nazwa | Wskazuje na |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | nazwę w `dk.figala.app` (z wyniku polecenia) |
| `CNAME` | `ahasend2._domainkey.example.com` | nazwę w `dk.figala.app` (z wyniku polecenia) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (tutaj wracają odbicia) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, tylko jeśli nie masz jeszcze DMARC (zaostrzenie go należy do ciebie) |

Twoja dotychczasowa poczta (MX, SPF dostawcy skrzynki) się nie zmienia. `figala mail domains status example.com` (lub
`mail_dns_status`) pokazuje każdy rekord wraz z tym, co DNS obecnie zwraca.

Dopóki domena nie jest aktywna:

- **W planie darmowym** nie masz własnej domeny nadawcy (własna domena wymaga płatnego planu). Aplikacja wysyła z
  `<name>@apps.figala.app`, gdzie `<name>` to adres projektu w figala.app, do dowolnego odbiorcy. Odpowiedzi trafiają do
  właściciela projektu, chyba że aplikacja ustawi własny `Reply-To`.
- **W płatnym planie** aplikacja może wysyłać wiadomości testowe z `<project>@sandbox.figala.dev`, tylko na zweryfikowane
  adresy zespołu projektu (50 dziennie na projekt).

## Limity

- **Miesięcznie**, zależnie od planu: darmowy 200 (najwyżej 50 dziennie), Pro 2,500, Business 5,000, Studio 5,000, Agency 10,000
  wiadomości; więcej w pakietach po 10,000 (nie w planie darmowym). Przy 80% dostajesz powiadomienie; przy 100% serwer odrzuca nowe wiadomości (`550 [mail.quota]`) do następnego
  miesiąca albo do dokupienia pakietu.
- **W pierwszych 14 dniach nowego projektu**: najwyżej 100 wiadomości dziennie w płatnym planie (w planie darmowym nadal 50 dziennie).
- **Jeden odbiorca na wiadomość**, najwyżej 10 MB.
- **Masowa wysyłka jest odrzucana.** Jeśli ta sama wiadomość trafia w ciągu godziny do wielu różnych adresów (20 w przypadku
  nowego projektu), wysyłanie dla projektu zostaje wstrzymane: tak wygląda zhakowany formularz kontaktowy.
- Tymczasowe odrzucenie ma kod `451`: ponów próbę później; klienty SMTP robią to same.

## Odbicia, skargi i log

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Twarde odbicie lub zgłoszenie spamu umieszcza adres na liście wykluczeń projektu: wiadomości do niego są odrzucane z kodem
`550`, dzięki czemu reputacja nadawcy pozostaje czysta. Jeśli adres znów działa, usuń go poleceniem
`figala mail suppressions remove <address>`. Przez MCP: `mail_log`, `mail_suppressions`.

## Wychodzący ruch SMTP do innych dostawców

Serwery nie zezwalają na wychodzące połączenia do internetu na portach 25, 465 i 587. Aby wysyłać przez innego dostawcę
(na przykład usługę newsletterową), użyj jego API HTTP.
