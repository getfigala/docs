---
description: E-maile transakcyjne z twojej aplikacji w Figala: włączanie, zmienne SMTP, domena nadawcy z trzema rekordami CNAME i DMARC, limity miesięczne, odbicia i dziennik.
nav: E-mail aplikacji
updated: 2026-12-24
source: email.md
source_hash: fed3fb6da50cbfce
translation: machine
---
# E-mail aplikacji

Twoja aplikacja może wysyłać e-maile transakcyjne (potwierdzenia rejestracji, resetowanie haseł, potwierdzenia płatności, powiadomienia) z twojej własnej
domeny przez SMTP. Figala przyjmuje wiadomość, przechowuje ją do momentu dostarczenia oraz zapisuje odbicia i skargi. Nie
ma skrzynek pocztowych, przekierowań ani newsletterów: e-mail aplikacji służy do wiadomości, które jedna osoba dostaje dlatego, że zrobiła
coś w twojej aplikacji.

## Włączanie

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Możesz też użyć poleceń `figala mail enable` i `figala mail domains add example.com`; przez MCP: `mail_setup`. Każda usługa projektu
dostaje wtedy własne dane uwierzytelniające SMTP w tych zmiennych:

| Zmienna | Wartość |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS od pierwszego bajtu) |
| `SMTP_USER`, `SMTP_PASSWORD` | dane uwierzytelniające usługi |
| `SMTP_FROM` | `noreply@<your domain>`, gdy domena nadawcy jest aktywna; wcześniej adres współdzielony, `<name>@apps.figala.app` |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

W `figala.toml` odwołuj się do nich w postaci `${{mail.SMTP_URL}}`. Dane uwierzytelniające działają tylko z własnego
środowiska danej usługi; aplikacja działająca gdzie indziej nie może ich użyć.

## Twoja domena nadawcy

Nadawca (`From` oraz adres w kopercie) musi należeć do domeny nadawcy projektu lub jej subdomeny. Dodaj domenę główną
(`example.com`); Figala poda trzy rekordy `CNAME` oraz rekord `DMARC`, jeśli domena go nie ma:

| Typ | Nazwa | Wskazuje na |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | nazwa w `dk.figala.app` (z danych wyjściowych) |
| `CNAME` | `ahasend2._domainkey.example.com` | nazwa w `dk.figala.app` (z danych wyjściowych) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (tu wracają odbicia) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, tylko jeśli nie masz jeszcze DMARC (zaostrzenie zasad zależy od ciebie) |

Dane wyjściowe zawierają nazwę twojego dostawcy DNS, link do jego strony DNS i nazwy rekordów w takiej postaci, jakiej ta strona wymaga
(więcej informacji: [Własne domeny](domains.md)). W Cloudflare pozostaw te rekordy `CNAME` w trybie „tylko DNS” (szara chmurka).

Twoja dotychczasowa poczta (MX, SPF dostawcy skrzynek pocztowych) się nie zmienia. `figala mail domains status example.com` (lub
`mail_dns_status`) pokazuje każdy rekord wraz z tym, co DNS odpowiada w tej chwili.

## Zanim twoja domena będzie aktywna

Aplikacja wysyła wiadomości ze współdzielonego adresu `<name>@apps.figala.app`, gdzie `<name>` to adres projektu w figala.app, do dowolnego
odbiorcy. Odpowiedzi trafiają do właściciela projektu, chyba że aplikacja ustawi własny nagłówek `Reply-To`. Zasady dotyczące tego adresu są takie same
w każdym planie:

- najwyżej **50 wiadomości dziennie i 200 miesięcznie** na projekt;
- jedna skarga na spam lub trzy odbicia w ciągu 30 dni zamykają ten adres dla projektu, ponieważ wszystkie aplikacje, które z niego korzystają, mają wspólną
  reputację. W płatnym planie twoja własna domena wysyła dalej; w planie darmowym wysyłka jest wstrzymana, dopóki nie sprawdzimy sprawy.

W planie darmowym jest to jedyny nadawca: własna domena nadawcy wymaga płatnego planu. W płatnym planie, gdy twoja domena będzie
aktywna, **wdróż aplikację ponownie**: wdrożenie wpisuje nowy adres do `SMTP_FROM`. Do tego czasu działająca aplikacja może nadal wysyłać
wiadomości z adresu współdzielonego.

## Limity

- **Miesięcznie**, w ramach planu: darmowy 200 (najwyżej 50 dziennie), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  wiadomości; więcej w pakietach po 10,000 (nie w planie darmowym). Przy 80% dostajesz powiadomienie; przy 100% serwer odrzuca nowe wiadomości (`550 [mail.quota]`) do następnego
  miesiąca lub do zakupu pakietu. Z adresu współdzielonego można wysłać najwyżej 200 z nich.
- **W pierwszych 14 dniach nowego projektu**: najwyżej 100 wiadomości dziennie w płatnym planie (w planie darmowym nadal obowiązuje 50 dziennie). Później
  nie ma limitu dziennego: liczy się limit miesięczny, a w ciągu jednej godziny wychodzi najwyżej jedna czwarta tego limitu (powyżej: `451`).
- **Jeden odbiorca na wiadomość**, najwyżej 10 MB.
- **Wysyłka masowa jest odrzucana.** Jeśli ta sama wiadomość trafia w ciągu godziny na wiele różnych adresów (20 w przypadku nowego
  projektu), wysyłka zostaje wstrzymana dla całego projektu: tak właśnie wygląda przejęty przez atakującego formularz kontaktowy.
- Tymczasowa odmowa to `451`: ponów próbę później, tak jak klienty SMTP robią to samodzielnie.

## Odbicia, skargi i dziennik

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Twarde odbicie lub skarga na spam powoduje dodanie adresu do listy wykluczeń projektu: wiadomości na ten adres są odrzucane z kodem
`550`, dzięki czemu twoja reputacja nadawcy pozostaje dobra. Jeśli adres znów działa, usuń go z listy poleceniem
`figala mail suppressions remove <address>`. Przez MCP: `mail_log`, `mail_suppressions`.

## Wychodzący SMTP do innych dostawców

Serwery nie zezwalają na połączenia wychodzące do internetu na portach 25, 465 i 587. Aby wysyłać przez innego
dostawcę (na przykład usługę newsletterową), użyj jego HTTP API.
