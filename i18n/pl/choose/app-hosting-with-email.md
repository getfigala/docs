---
description: Które platformy hostingu aplikacji mogą wysyłać e-maile Twojej aplikacji (linki do logowania, potwierdzenia płatności), ile to kosztuje i które z nich blokują porty SMTP 25, 465 i 587.
nav: Hosting z wysyłką e-maili
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: dd3c73349aa08f5b
translation: machine
---
# Hosting aplikacji, który może wysyłać e-maile

**Krótka odpowiedź.** Większość platform dla aplikacji nie wysyła e-maili, a kilka blokuje porty SMTP, więc Twoja aplikacja potrzebuje drugiego dostawcy
z HTTP API. W Figala i Upsun e-mail z aplikacji jest częścią planu. Nodion i Scaleway mają własną usługę z ceną za
wiadomość, Cloudflare zawiera 3,000 wiadomości w Workers Paid, a Heroku i Clever Cloud oferują e-mail jako dodatek.

Autorem tej strony jest Figala. Fakty o pozostałych platformach pochodzą z ich własnych stron, odczytanych 23 grudnia 2026 i wymienionych
w sekcji [Źródła](sources.md#hosting-that-sends-email). Strona dotyczy e-maili **transakcyjnych**: linku do logowania, potwierdzenia płatności, powiadomienia. Newslettery wymagają
usługi newsletterowej na każdej platformie.

## Czy e-mail jest w planie?

| Platforma | E-mail z aplikacji | Cena |
|---|---|---|
| **Figala** | w każdym planie, przez SMTP, w płatnych planach z Twojej własnej domeny | 200 wiadomości miesięcznie w Free, 2,500 w Pro, 5,000 w Business |
| **Upsun** | w planie, relay przez SendGrid; bez gwarancji dostarczenia | w cenie |
| **Nodion** | własny relay SMTP | 0.00025 € za dostarczoną wiadomość |
| **Scaleway** | własna usługa, osobny produkt | 300 wiadomości za darmo, potem 0.25 € za 1,000 |
| **Cloudflare** | własna usługa z Workers Paid, przez API lub SMTP | 3,000 miesięcznie w cenie, potem $0.35 za 1,000 |
| **Clever Cloud** | dodatek (MailPace) | zależnie od rozmiaru dodatku |
| **Heroku** | dodatki innych firm | ustala każda firma |
| **Scalingo**, **Hostim.dev** | nie, same o tym informują | |
| **Pethost** | brak w ofercie; podaje porty, które działają z innym dostawcą | |

W dokumentacji Render, Railway, Vercel, Fly.io, Sliplane, Northflank i Zerops nie znaleźliśmy ich własnej usługi
e-mail.

## Które platformy blokują SMTP

Jeśli Twój framework wysyła przez SMTP, sprawdź to najpierw: aplikacja działa na Twoim komputerze, a na serwerze połączenie przekracza limit
czasu.

| Platforma | Port 25 | Port 465 | Port 587 |
|---|---|---|---|
| **Figala** | zamknięty | zamknięty dla innych, otwarty dla własnego `smtp.figala.app` | zamknięty |
| **DigitalOcean App Platform** | zamknięty | zamknięty | zamknięty |
| **Pethost** | zamknięty | zamknięty | zamknięty; 2525 i 2587 działają |
| **Railway** w Free, Trial i Hobby | zamknięty | zamknięty | zamknięty; otwarty od Pro |
| **Render** w darmowych usługach webowych | zamknięty | zamknięty | zamknięty; w płatnych zamknięty jest tylko 25 |
| **Scaleway** Serverless Containers | zamknięty | zamknięty | nie ma go na liście zamkniętych |
| **Zerops** | zamknięty | zamknięty | otwarty |
| **Vercel**, **Upsun** | zamknięty | otwarty | otwarty |
| **Scalingo**, **Koyeb** | zamknięty | nieudokumentowany | zalecany port |
| **Heroku** | zamknięty w Common Runtime | nieudokumentowany | nieudokumentowany |

Dla Clever Cloud, Sliplane, Northflank, Nodion, Hostim.dev i Fly.io nie znaleźliśmy listy zamkniętych portów.

Platformy zamykają te porty, ponieważ jedna zhakowana aplikacja, która wysyła spam, psuje reputację adresu wszystkich na tym samym serwerze.

## Wysyłanie e-maili z aplikacji w Figala

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Po następnym wdrożeniu każda usługa ma `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` i
`SMTP_FROM`. Działa z nimi każda biblioteka, która obsługuje SMTP:

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Dla własnej domeny dodaj trzy rekordy `CNAME`; Figala podpisuje wiadomości za pomocą DKIM i obsługuje zwroty. Twoja skrzynka pocztowa w Google
lub Microsoft się nie zmienia. Dopóki domena nie jest aktywna, aplikacja wysyła z adresu w `apps.figala.app`, do 50
wiadomości dziennie i 200 miesięcznie. Wszystko inne znajdziesz na stronie [E-mail aplikacji](../email.md).

Twój agent też może to zrobić:

<!-- prompt -->

> Włącz e-mail dla tej aplikacji w Figala, wysyłaj wiadomości do resetowania hasła z example.com i powiedz mi, które rekordy DNS mam dodać.

<!-- /prompt -->

## Kiedy lepszy jest osobny dostawca e-mail

- **Więcej niż około 15,000 wiadomości miesięcznie** lub dedykowany adres IP.
- **Newslettery i marketing.** Figala odrzuca wysyłkę masową: jeśli jedna wiadomość trafia na wiele adresów, wysyłanie zostaje zatrzymane.
- **Odbieranie e-maili.** Figala nie odbiera wiadomości dla Twojej aplikacji.
- **Twoje inne aplikacje już wysyłają przez tego samego dostawcę.** Używaj jego HTTP API w Figala; działa ono przez port 443, który jest
  otwarty.

## Pytania

### Czy potrzebuję SPF, DKIM i DMARC?

Tak, na każdej platformie. Bez nich wiadomość trafia do folderu ze spamem. W Figala trzy rekordy `CNAME` zawierają SPF i
DKIM, a jeśli Twoja domena nie ma rekordu DMARC, pokazujemy go.

### Co się dzieje po przekroczeniu miesięcznego limitu?

W Figala dostajesz powiadomienie przy 80%. Przy 100% serwer odrzuca nowe wiadomości z jasnym błędem do następnego miesiąca lub do momentu, gdy kupisz
pakiet 10,000. Nie ma automatycznego obciążenia.

### Czy mogę sprawdzić, czy wiadomość dotarła?

`figala mail log --recipient anna@example.org` pokazuje, co stało się z każdą wiadomością. Adres, z którego wiadomość wróciła, trafia na
listę wykluczeń, dzięki czemu Twoja domena zachowuje reputację.
