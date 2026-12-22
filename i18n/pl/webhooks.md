---
description: Powiadomienia z Figala przez e-mail, webhook, Slack, Discord i Telegram: zdarzenia, podpisane żądanie webhooka i sposób jego weryfikacji, ponowienia przez 24 godziny oraz podłączanie każdego kanału.
nav: Powiadomienia i webhooki
updated: 2026-12-05
source: webhooks.md
source_hash: 4f33184b944616d3
translation: machine
---
# Powiadomienia i webhooki

Figala informuje cię, gdy coś wymaga twojej uwagi: wdrożenie się nie powiodło, domena zaczęła działać, limit jest bliski
wyczerpania, kopia zapasowa się nie wykonuje. Każde zdarzenie może trafić na e-mail, do twojego własnego endpointu jako podpisany webhook oraz do Slacka, Discorda lub
Telegrama. Wybierasz to osobno dla każdego zdarzenia na stronie **Powiadomienia** w ustawieniach organizacji albo przez
[API](/docs/api).

## Kanały

| Kanał | Jak podłączyć | Co przychodzi |
|---|---|---|
| E-mail | zawsze włączony | wiadomość do każdego właściciela i administratora ze zweryfikowanym adresem |
| Webhook | twój adres URL https | podpisane żądanie `POST` w formacie JSON dla każdego zdarzenia |
| Slack | adres URL przychodzącego webhooka (`https://hooks.slack.com/services/…`) | krótka wiadomość z linkiem |
| Discord | adres URL webhooka kanału (`https://discord.com/api/webhooks/…`) | krótka wiadomość z linkiem; wzmianki są wyłączone |
| Telegram | jednorazowy link do bota Figala, w prywatnym czacie lub w grupie | krótka wiadomość z linkiem |

Organizacja może mieć do 10 kanałów. Nowy kanał Slack, Discord lub Telegram od razu otrzymuje wiadomość testową.
Adresy docelowe są przechowywane w postaci zaszyfrowanej; panel i API pokazują tylko host i ostatnie cztery znaki.

## Zdarzenia

| Zdarzenie | Kiedy | E-mail domyślnie |
|---|---|---|
| `deployment.failed` | build lub uruchomienie nie powiodło się, w dowolnym środowisku | tak |
| `deployment.succeeded` | nowe wdrożenie działa na żywo w środowisku produkcyjnym | nie |
| `deployment.rolled_back` | wycofanie działa na żywo w środowisku produkcyjnym | nie |
| `deployment.created` | wdrożenie trafiło do kolejki | nie |
| `preview.approval_required` | pull request z forka czeka na twoją akceptację | tak |
| `job.finished` | zadanie jednorazowe zakończyło się lub nie powiodło się | nie |
| `service.crashed` | działająca usługa w środowisku produkcyjnym ciągle się restartuje: 3 restarty w ciągu 10 minut lub 4 w ciągu 30; `data.restarts` zawiera liczbę restartów i okno czasowe, `data.exit` ostatni kod wyjścia | tak |
| `service.oom` | działającej usłudze w środowisku produkcyjnym zabrakło pamięci i została zrestartowana; `data.memory.limit_mb` to jej limit, `data.memory.plan_limit_mb` pamięć aplikacji projektu w ramach jego planu, `data.memory.instances` liczba instancji, w których działa (dzielą one tę pamięć) | tak |
| `domain.verified` | własna domena jest zweryfikowana, a jej certyfikat jest wystawiany | tak |
| `certificate.issued` | własna domena działa przez HTTPS | tak |
| `domain.failed` | konfiguracja własnej domeny utknęła lub jej rekordy zniknęły | tak |
| `domain.down` | działająca własna domena przestała odpowiadać (trzy kolejne sprawdzenia z zewnątrz: brak połączenia lub kod 5xx); raz na awarię | tak |
| `domain.recovered` | domena znów odpowiada po awarii; `data.domain.down_minutes` to czas jej trwania | tak |
| `certificate.expiring` | certyfikat działającej własnej domeny wygasa w ciągu 7 dni (odnowienie utknęło) | tak |
| `mail.domain_verified` | domena nadawcy dla e-maila aplikacji jest gotowa | tak |
| `mail.domain_failed` | domena nadawcy nie może wysyłać (rekordy zniknęły, konfiguracja wygasła, wstrzymana) | tak |
| `mail.suspended` | wysyłanie e-maili aplikacji zostało zawieszone (odbicia lub skargi powyżej progu) | tak |
| `quota.warning` | limit jest wykorzystany w 80% | tak |
| `quota.reached` | limit został osiągnięty | tak |
| `project.plan_changed` | projekt przeszedł na inny plan, na przykład z powrotem na plan darmowy po zakończeniu płatnej umowy | tak |
| `project.paused` | darmowy projekt został wstrzymany po 7 dniach bez rzeczywistego ruchu | zawsze |
| `project.deletion_warning` | wstrzymany darmowy projekt zostanie usunięty za 30 lub za 7 dni; przygotowywany jest świeży eksport jego danych, który po ukończeniu można pobrać ze strony projektu przez 7 dni | zawsze |
| `project.deleted` | wstrzymany darmowy projekt został usunięty po sześciu miesiącach | zawsze |
| `billing.payment_failed` | płatność nie powiodła się | zawsze |
| `database.backup_failed` | ciągła kopia zapasowa bazy danych nie działa | tak |
| `database.restore_test_failed` | comiesięczny test przywracania bazy danych nie powiódł się | tak |
| `database.restored` | przywracanie zakończyło się | nie |
| `security.scan_findings` | kontrola przed wdrożeniem wykryła sekret w kodzie, krytyczną podatność lub plik `.env` dodany do repozytorium | zawsze |
| `maintenance.scheduled` | Figala ogłosiła prace konserwacyjne platformy: zaplanowane co najmniej 5 dni wcześniej, a w przypadku pilnej poprawki bezpieczeństwa z krótszym wyprzedzeniem; `data.maintenance` zawiera tytuł, rodzaj, początek, koniec i komponenty, których dotyczą | zawsze |
| `maintenance.reminder` | ogłoszone prace konserwacyjne zaczynają się za 24 godziny | zawsze |
| `maintenance.canceled` | ogłoszone prace konserwacyjne się nie odbędą; `data.maintenance.cancel_reason` podaje powód | zawsze |

`service.crashed` i `service.oom` przychodzą najwyżej raz na godzinę dla danej usługi, a każde z nich najwyżej raz dziennie dla tego samego
wdrożenia; nie są wysyłane, gdy usługa jest wdrażana, uśpiona lub zatrzymana. Awaria podczas wdrażania przychodzi jako `deployment.failed`.

E-maila nie można wyłączyć dla `billing.payment_failed`, `security.scan_findings`, zdarzeń darmowych projektów
(`project.paused`, `project.deletion_warning`, `project.deleted`) oraz prac konserwacyjnych platformy (`maintenance.*`; aktualny
status i każdy incydent są na https://status.getfigala.com). Nowy kanał webhook, Slack, Discord lub Telegram otrzymuje
nieudane wdrożenia i wdrożenia, które zaczęły działać, awarie i restarty z powodu braku pamięci w środowisku produkcyjnym, podglądy czekające na akceptację,
domeny, zdarzenia darmowych projektów, nieudane kopie zapasowe i testy przywracania, wykryte problemy bezpieczeństwa oraz prace konserwacyjne platformy; możesz to zmienić dla każdego
zdarzenia.

## Żądanie webhooka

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

- `id` jest takie samo przy każdym ponowieniu tego samego zdarzenia: przetwarzaj każde `id` tylko raz.
- `ping` to zdarzenie testowe (z przycisku **Wyślij test** na stronie lub z `POST /v1/webhooks/{id}/test`).
- Odpowiedz dowolnym kodem `2xx` w ciągu 10 sekund. Przekierowania nie są wykonywane.

## Zweryfikuj podpis

Sekret podpisywania (`fgl_whsec_…`) jest pokazywany jeden raz, gdy tworzysz webhook lub rotujesz jego sekret. Podpis to
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Obliczaj go na podstawie surowej treści żądania, przed parsowaniem JSON, i odrzucaj
`t`, które różni się od twojego zegara o więcej niż 5 minut.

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

Po rotacji sekretu każde żądanie przez 24 godziny zawiera dwie wartości `v1`, jedną z nowym i jedną z poprzednim
sekretem, dzięki czemu możesz się przełączyć bez utraty żadnego zdarzenia.

## Ponowienia

Dostarczenie, które nie otrzyma kodu `2xx`, jest ponawiane po około 1 minucie, 5 minutach, 30 minutach, 2 godzinach, 6 godzinach, 12 godzinach
i 24 godzinach od zdarzenia (8 prób). Odpowiedź `429` z nagłówkiem `Retry-After` jest respektowana. Po 10 kolejnych nieudanych dostarczeniach
kanał zostaje wyłączony, a właściciele dostają e-mail; włącz go ponownie na stronie. Kanały Slack i Discord są
wyłączane od razu, gdy miejsce docelowe przestało istnieć (kanał zarchiwizowano lub webhook usunięto), a Telegram, gdy bota
zablokowano lub usunięto z grupy. Ostatnie 50 dostarczeń kanału, z kodem odpowiedzi, znajdziesz na stronie
i pod `GET /v1/notification-channels/{id}/deliveries`; nieudane dostarczenie można wysłać ponownie.

## Adresy webhooków

Adres URL musi zaczynać się od `https://`, nie może zawierać nazwy użytkownika ani hasła, musi używać portu 443 lub 1024-65535 i rozwiązywać się
wyłącznie na adresy publiczne. Jest to sprawdzane przy dodawaniu webhooka i ponownie przed każdym żądaniem, a żądanie trafia na
adres, który został sprawdzony.

## Podłącz Slacka, Discorda lub Telegrama

- **Slack:** w Slacku utwórz przychodzący webhook dla kanału (aplikację z włączonymi Incoming Webhooks), skopiuj jego
  adres URL i wklej go na stronie w sekcji **Slack**.
- **Discord:** w ustawieniach kanału, w **Integracje**, **Webhooki**, utwórz webhook, skopiuj jego adres URL i wklej go w sekcji
  **Discord**.
- **Telegram:** wybierz **Połącz** w sekcji **Telegram**. Link otwiera bota Figala; naciśnij **Start** (lub wybierz grupę, do której
  chcesz dodać bota). Link jest ważny przez 30 minut i działa jeden raz.
