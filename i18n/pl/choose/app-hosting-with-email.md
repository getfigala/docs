---
description: Które platformy hostingu aplikacji mogą wysyłać e-maile Twojej aplikacji (linki do logowania, potwierdzenia płatności), ile to kosztuje i które z nich blokują porty SMTP 25, 465 i 587.
nav: Hosting, który wysyła e-maile
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: 13ae849d9fe97449
translation: machine
---
# Hosting aplikacji, który może wysyłać e-maile

**Krótka odpowiedź.** Większość platform dla aplikacji nie wysyła e-maili, a kilka blokuje porty SMTP, więc Twoja aplikacja potrzebuje drugiego dostawcy z
API przez HTTP. W Figala i Upsun e-mail z aplikacji jest częścią planu. Nodion i Scaleway mają własną usługę z ceną za
wiadomość, Cloudflare zawiera 3,000 wiadomości w Workers Paid, a Heroku i Clever Cloud oferują e-mail jako dodatek.

Tę stronę napisała Figala. Fakty o pozostałych platformach pochodzą z ich własnych stron, odczytanych 23 grudnia 2026 i wymienionych
w sekcji [Źródła](sources.md#hosting-that-sends-email). Strona dotyczy e-maili **transakcyjnych**: linku do logowania, potwierdzenia płatności, powiadomienia. Newslettery wymagają
usługi do newsletterów na każdej platformie.

## Czy e-mail jest w planie?

| Platforma | E-mail z aplikacji | Cena |
|---|---|---|
| **Figala** | w każdym planie, przez SMTP, w planach płatnych z Twojej własnej domeny | 200 wiadomości miesięcznie w Free, 2,500 w Pro, 5,000 w Business |
| **Upsun** | w planie, relay przez SendGrid; bez gwarancji dostarczenia | w cenie |
| **Nodion** | własny relay SMTP | 0.00025 € za dostarczoną wiadomość |
| **Scaleway** | własna usługa, osobny produkt | 300 wiadomości za darmo, potem 0.25 € za 1,000 |
| **Cloudflare** | własna usługa z Workers Paid, przez API lub SMTP | 3,000 miesięcznie w cenie, potem $0.35 za 1,000 |
| **Clever Cloud** | dodatek (MailPace) | zależnie od rozmiaru dodatku |
| **Heroku** | dodatki innych firm | ustala każda firma |
| **Scalingo**, **Hostim.dev** | nie, same o tym informują | |
| **Pethost** | nie ma w planie; podaje porty, które działają z innym dostawcą | |

W przypadku Render, Railway, Vercel, Fly.io, Sliplane, Northflank i Zerops nie znaleźliśmy w ich dokumentacji
własnej usługi e-mail.

## Które platformy blokują SMTP

Jeśli Twój framework wysyła przez SMTP, sprawdź to najpierw: aplikacja działa na Twoim komputerze, a na serwerze połączenie kończy się
przekroczeniem limitu czasu.

| Platforma | Port 25 | Port 465 | Port 587 |
|---|---|---|---|
| **Figala** | zamknięty | zamknięty dla innych, otwarty dla własnego `smtp.figala.app` | zamknięty |
| **DigitalOcean App Platform** | zamknięty | zamknięty | zamknięty |
| **Pethost** | zamknięty | zamknięty | zamknięty; działają 2525 i 2587 |
| **Railway** w planach Free, Trial i Hobby | zamknięty | zamknięty | zamknięty; otwarty od planu Pro |
| **Render** w darmowych usługach webowych | zamknięty | zamknięty | zamknięty; w płatnych zamknięty jest tylko 25 |
| **Scaleway** Serverless Containers | zamknięty | zamknięty | nie ma go na liście zamkniętych |
| **Zerops** | zamknięty | zamknięty | otwarty |
| **Vercel**, **Upsun** | zamknięty | otwarty | otwarty |
| **Scalingo**, **Koyeb** | zamknięty | nieudokumentowany | zalecany port |
| **Heroku** | zamknięty w Common Runtime | nieudokumentowany | nieudokumentowany |

W przypadku Clever Cloud, Sliplane, Northflank, Nodion, Hostim.dev i Fly.io nie znaleźliśmy listy zamkniętych portów.

Platformy zamykają te porty, bo jedna zhakowana aplikacja, która wysyła spam, psuje adres wszystkim na tym samym serwerze.

## Wysyłanie e-maili z aplikacji na Figala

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

Dla własnej domeny dodaj trzy rekordy `CNAME`; Figala podpisuje wiadomości za pomocą DKIM i obsługuje odbicia. Twoja skrzynka w Google
lub Microsoft się nie zmienia. Dopóki domena nie jest aktywna, plan darmowy wysyła z adresu w domenie `apps.figala.app`, a plan
płatny wysyła wiadomości testowe do Twojego zespołu. Cała reszta jest na stronie [E-mail aplikacji](../email.md).

Twój agent też może to zrobić:

<!-- prompt -->

> Włącz e-mail dla tej aplikacji na Figala, wysyłaj wiadomości do resetowania hasła z example.com i powiedz mi, które rekordy DNS dodać.

<!-- /prompt -->

## Kiedy osobny dostawca e-mail jest lepszy

- **Więcej niż około 15,000 wiadomości miesięcznie** albo dedykowany adres IP.
- **Newslettery i marketing.** Figala odmawia wysyłki masowej: jeśli jedna wiadomość trafia na wiele adresów, wysyłanie zostaje zatrzymane.
- **Odbieranie e-maili.** Figala nie odbiera wiadomości dla Twojej aplikacji.
- **Twoje inne aplikacje już wysyłają przez tego samego dostawcę.** Użyj jego API przez HTTP na Figala; działa ono przez port 443, który jest
  otwarty.

## Pytania

### Czy potrzebuję SPF, DKIM i DMARC?

Tak, na każdej platformie. Bez nich wiadomość ląduje w folderze ze spamem. Na Figala trzy rekordy `CNAME` zawierają SPF i
DKIM, a jeśli Twoja domena nie ma rekordu DMARC, pokazujemy go.

### Co się dzieje po przekroczeniu miesięcznego limitu?

Na Figala dostajesz powiadomienie przy 80%. Przy 100% serwer odrzuca nowe wiadomości z jasnym błędem do następnego miesiąca albo do chwili, gdy kupisz
pakiet 10,000. Nie ma automatycznego naliczania opłat.

### Czy mogę sprawdzić, czy wiadomość dotarła?

`figala mail log --recipient anna@example.org` pokazuje, co się stało z każdą wiadomością. Adres, z którego wiadomość się odbiła, trafia na
listę wykluczeń, dzięki czemu Twoja domena zachowuje reputację.
