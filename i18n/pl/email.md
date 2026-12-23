---
description: Transakcyjne wiadomości e-mail z twojej aplikacji na Figala: włączanie, zmienne SMTP, domena nadawcy z trzema rekordami CNAME i DMARC, limity miesięczne, zwroty i dziennik.
nav: E-mail aplikacji
updated: 2026-12-23
source: email.md
source_hash: d0e09d7578c55a34
translation: machine
---
# E-mail aplikacji

Twoja aplikacja może wysyłać transakcyjne wiadomości e-mail (potwierdzenia rejestracji, resetowanie hasła, rachunki, powiadomienia) z twojej własnej
domeny przez SMTP. Figala przyjmuje wiadomość, przechowuje ją do momentu dostarczenia oraz rejestruje zwroty i skargi. Nie
ma skrzynek pocztowych, przekazywania ani newsletterów: e-mail aplikacji służy do wiadomości, które jedna osoba dostaje dlatego, że
zrobiła coś w twojej aplikacji.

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
| `SMTP_FROM` | `noreply@<your domain>`, gdy domena nadawcy jest aktywna; wcześniej w planie bezpłatnym `<name>@apps.figala.app`, a w planie płatnym nadawca testowy |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

W `figala.toml` odwołuj się do nich jako `${{mail.SMTP_URL}}`. Dane uwierzytelniające działają tylko z własnego
środowiska danej usługi; aplikacja działająca gdzie indziej nie może ich użyć.

## Twoja domena nadawcy

Nadawca (`From` oraz koperta) musi należeć do domeny nadawcy projektu lub jej subdomeny. Dodaj domenę główną
(`example.com`); Figala poda trzy rekordy `CNAME` oraz rekord `DMARC`, jeśli domena go nie ma:

| Typ | Nazwa | Wskazuje na |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | nazwę w `dk.figala.app` (z danych wyjściowych) |
| `CNAME` | `ahasend2._domainkey.example.com` | nazwę w `dk.figala.app` (z danych wyjściowych) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (tu wracają zwroty) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, tylko jeśli nie masz jeszcze DMARC (zaostrzenie go zależy od ciebie) |

Twoja dotychczasowa poczta (MX, SPF dostawcy skrzynek pocztowych) się nie zmienia. `figala mail domains status example.com` (lub
`mail_dns_status`) pokazuje każdy rekord wraz z tym, co DNS odpowiada w tej chwili.

Dopóki domena nie jest aktywna:

- **W planie bezpłatnym** nie ma własnej domeny nadawcy (własna domena wymaga planu płatnego). Aplikacja wysyła z adresu
  `<name>@apps.figala.app`, gdzie `<name>` to adres projektu w figala.app, do dowolnego odbiorcy. Odpowiedzi trafiają do
  właściciela projektu, chyba że aplikacja ustawi własny nagłówek `Reply-To`.
- **W planie płatnym** aplikacja może wysyłać wiadomości testowe z adresu `<project>@sandbox.figala.dev`, tylko na zweryfikowane adresy
  zespołu projektu (50 dziennie na projekt).

## Limity

- **Miesięcznie**, w ramach planu: bezpłatny 200 (najwyżej 50 dziennie), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  wiadomości; więcej w pakietach po 10,000 (nie w planie bezpłatnym). Przy 80% dostajesz powiadomienie; przy 100% serwer odrzuca nowe wiadomości (`550 [mail.quota]`) do następnego
  miesiąca lub do dokupienia pakietu.
- **W pierwszych 14 dniach nowego projektu**: najwyżej 100 wiadomości dziennie w planie płatnym (w planie bezpłatnym pozostaje 50 dziennie).
- **Jeden odbiorca na wiadomość**, najwyżej 10 MB.
- **Wysyłka masowa jest odrzucana.** Jeśli ta sama wiadomość trafia w ciągu godziny na wiele różnych adresów (20 w przypadku nowego
  projektu), wysyłanie zostaje zatrzymane dla całego projektu: tak właśnie wygląda przejęty formularz kontaktowy.
- Tymczasowa odmowa to `451`: ponów próbę później, tak jak klienty SMTP robią to samodzielnie.

## Zwroty, skargi i dziennik

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Trwały zwrot lub skarga na spam powoduje dodanie adresu do listy wykluczeń projektu: wiadomości na ten adres są odrzucane z kodem
`550`, dzięki czemu twoja reputacja nadawcy pozostaje dobra. Jeśli adres znowu działa, usuń go z listy poleceniem
`figala mail suppressions remove <address>`. Przez MCP: `mail_log`, `mail_suppressions`.

## Wychodzący SMTP do innych dostawców

Serwery nie zezwalają na połączenia wychodzące do internetu na portach 25, 465 i 587. Aby wysyłać przez innego
dostawcę (na przykład usługę newsletterową), użyj jego HTTP API.
