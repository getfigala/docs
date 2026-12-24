---
description: Powiadomienia z Figala przez e-mail, webhook, Slack, Discord i Telegram: zdarzenia, podpisane żądanie webhooka i sposób jego weryfikacji, ponowne próby przez 24 godziny oraz podłączanie każdego kanału.
nav: Powiadomienia i webhooki
updated: 2026-12-23
source: webhooks.md
source_hash: 1c53cdead4126fec
translation: machine
---
# Powiadomienia i webhooki

Figala informuje cię, gdy coś wymaga twojej uwagi: wdrożenie się nie powiodło, domena zaczęła działać, limit jest blisko,
kopia zapasowa się nie udaje. Każde zdarzenie może trafić na e-mail, do twojego własnego endpointu jako podpisany webhook oraz do Slacka, Discorda lub
Telegrama. Wybierasz to dla każdego zdarzenia na stronie **Powiadomienia** w ustawieniach organizacji albo przez
[API](/docs/api).

## Kanały

| Kanał | Jak podłączyć | Co przychodzi |
|---|---|---|
| E-mail | zawsze włączony | wiadomość do każdego właściciela i administratora ze zweryfikowanym adresem |
| Webhook | twój adres URL https | podpisane żądanie `POST` w formacie JSON dla każdego zdarzenia |
| Slack | adres URL webhooka przychodzącego (`https://hooks.slack.com/services/…`) | krótka wiadomość z linkiem |
| Discord | adres URL webhooka kanału (`https://discord.com/api/webhooks/…`) | krótka wiadomość z linkiem; wzmianki są wyłączone |
| Telegram | jednorazowy link do bota Figala, w czacie prywatnym lub w grupie | krótka wiadomość z linkiem |

Organizacja może mieć do 10 kanałów. Nowy kanał Slack, Discord lub Telegram od razu otrzymuje wiadomość testową.
Adresy docelowe są przechowywane w postaci zaszyfrowanej; panel i API pokazują tylko host i cztery ostatnie znaki.

## Zdarzenia

| Zdarzenie | Kiedy | E-mail domyślnie |
|---|---|---|
| `deployment.failed` | build lub uruchomienie nie powiodło się, w dowolnym środowisku | tak |
| `deployment.succeeded` | nowe wdrożenie działa na żywo w produkcji | nie |
| `deployment.rolled_back` | wycofanie działa na żywo w produkcji | nie |
| `deployment.created` | wdrożenie zostało dodane do kolejki | nie |
| `preview.approval_required` | pull request z forka czeka na twoje zatwierdzenie | tak |
| `job.finished` | zadanie jednorazowe zakończyło się lub nie powiodło | nie |
| `service.crashed` | działająca na żywo usługa w produkcji ciągle się restartuje: 3 restarty w ciągu 10 minut lub 4 w ciągu 30; `data.restarts` zawiera liczbę i okno czasowe, `data.exit` ostatni kod wyjścia | tak |
| `service.oom` | działającej na żywo usłudze w produkcji zabrakło pamięci i została zrestartowana; `data.memory.limit_mb` to jej limit, `data.memory.plan_limit_mb` to pamięć aplikacji projektu w ramach jego planu, `data.memory.instances` to liczba instancji, w których działa (współdzielą one tę pamięć) | tak |
| `service.down` | działająca na żywo aplikacja płatnego projektu przestała odpowiadać pod swoim adresem `figala.app` (trzy kontrole z rzędu z zewnątrz: brak połączenia lub 5xx); raz na każdą przerwę w działaniu | tak |
| `service.recovered` | aplikacja znów odpowiada po przerwie w działaniu; `data.outage.down_minutes` to długość przerwy | tak |
| `service.errors` | wiele żądań do działającej na żywo aplikacji płatnego projektu kończy się błędem serwera: co najmniej 10 odpowiedzi 5xx w ciągu 5 minut i co najmniej 20% wszystkich; `data.errors` zawiera liczbę błędów, liczbę żądań i wartość procentową | tak |
| `domain.verified` | własna domena jest zweryfikowana, a jej certyfikat jest wystawiany | tak |
| `certificate.issued` | własna domena działa na żywo przez HTTPS | tak |
| `domain.failed` | konfiguracja własnej domeny utknęła lub jej rekordy zniknęły | tak |
| `domain.down` | działająca na żywo własna domena przestała odpowiadać (trzy kontrole z rzędu z zewnątrz: brak połączenia lub 5xx); raz na każdą przerwę w działaniu | tak |
| `domain.recovered` | domena znów odpowiada po przerwie w działaniu; `data.domain.down_minutes` to długość przerwy | tak |
| `certificate.expiring` | certyfikat działającej na żywo własnej domeny wygasa w ciągu 7 dni (odnowienie utknęło) | tak |
| `mail.domain_verified` | domena nadawcy dla e-maila aplikacji jest gotowa | tak |
| `mail.domain_failed` | domena nadawcy nie może wysyłać (rekordy zniknęły, konfiguracja wygasła, wstrzymana) | tak |
| `mail.suspended` | wysyłanie e-maili aplikacji zostało zawieszone lub współdzielony adres został zamknięty dla projektu (odbicia lub skargi powyżej progu) | tak |
| `quota.warning` | limit jest wykorzystany w 80% | tak |
| `quota.reached` | limit został osiągnięty | tak |
| `project.plan_changed` | projekt przeszedł na inny plan, na przykład z powrotem na plan darmowy po zakończeniu płatnej umowy | tak |
| `project.paused` | darmowy projekt został wstrzymany po 7 dniach bez rzeczywistego ruchu | zawsze |
| `project.deletion_warning` | wstrzymany darmowy projekt zostanie usunięty za 30 lub za 7 dni; przygotowywany jest świeży eksport jego danych, który po ukończeniu można pobrać na stronie projektu przez 7 dni | zawsze |
| `project.deleted` | wstrzymany darmowy projekt został usunięty po sześciu miesiącach | zawsze |
| `billing.payment_failed` | płatność się nie powiodła | zawsze |
| `database.backup_failed` | ciągła kopia zapasowa bazy danych się nie udaje | tak |
| `database.restore_test_failed` | comiesięczny test przywracania bazy danych nie powiódł się | tak |
| `database.restored` | przywracanie zostało zakończone | nie |
| `security.scan_findings` | kontrola przed wdrożeniem wykryła sekret w kodzie, krytyczną podatność lub plik `.env` dodany do repozytorium | zawsze |
| `maintenance.scheduled` | Figala ogłosiła konserwację platformy: planowaną z wyprzedzeniem co najmniej 5 dni, pilną poprawkę bezpieczeństwa z krótszym wyprzedzeniem; `data.maintenance` zawiera tytuł, rodzaj, początek, koniec i komponenty, których dotyczy | zawsze |
| `maintenance.reminder` | ogłoszona konserwacja zaczyna się za 24 godziny | zawsze |
| `maintenance.canceled` | ogłoszona konserwacja się nie odbędzie; `data.maintenance.cancel_reason` podaje powód | zawsze |

`service.crashed`, `service.oom` i `service.errors` przychodzą najwyżej raz na godzinę dla każdej usługi, a każde z nich najwyżej raz
dziennie dla tego samego wdrożenia; nie są wysyłane, gdy usługa jest wdrażana, uśpiona lub zatrzymana. Awaria podczas wdrażania przychodzi jako
`deployment.failed`.

Kontrola dostępności to jedno żądanie `GET /` na minutę z maszyny w Helsinkach, spoza platformy. Aplikacja z działającą na żywo własną domeną jest
sprawdzana pod tą domeną (`domain.down`, `domain.recovered`), każda inna aplikacja płatnego projektu pod swoim adresem `figala.app`. Każda
odpowiedź poniżej 500 oznacza, że aplikacja działa, także strona logowania lub 404. Aplikacje darmowych projektów nie są sprawdzane: żądania
nie pozwalałyby im się uśpić.

E-maila nie można wyłączyć dla `billing.payment_failed`, `security.scan_findings`, zdarzeń darmowego projektu
(`project.paused`, `project.deletion_warning`, `project.deleted`) i konserwacji platformy (`maintenance.*`; bieżący
status i wszystkie incydenty są na https://status.getfigala.com). Nowy kanał webhook, Slack, Discord lub Telegram otrzymuje
powiadomienia o nieudanych i działających na żywo wdrożeniach, przerwach w działaniu, błędach serwera, awariach i restartach z powodu braku pamięci w produkcji, podglądach czekających na zatwierdzenie,
domenach, zdarzeniach darmowego projektu, nieudanych kopiach zapasowych i testach przywracania, wykrytych problemach bezpieczeństwa oraz konserwacji platformy; możesz to zmienić dla każdego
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

- `id` jest takie samo przy każdej ponownej próbie dla tego samego zdarzenia: przetwarzaj każde `id` tylko raz.
- `ping` to zdarzenie testowe (z przycisku **Wyślij test** na stronie lub z `POST /v1/webhooks/{id}/test`).
- Odpowiedz dowolnym kodem `2xx` w ciągu 10 sekund. Przekierowania nie są obsługiwane.

## Weryfikacja podpisu

Sekret podpisywania (`fgl_whsec_…`) jest pokazywany raz, gdy tworzysz webhook lub rotujesz jego sekret. Podpis to
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Oblicz go na surowej treści żądania, przed parsowaniem JSON, i odrzuć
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

Po rotacji sekretu każde żądanie zawiera przez 24 godziny dwie wartości `v1`, jedną z nowym i jedną z
poprzednim sekretem, więc możesz się przełączyć bez utraty żadnego zdarzenia.

## Ponowne próby

Dostarczenie, które nie otrzyma `2xx`, jest ponawiane po około 1 minucie, 5 minutach, 30 minutach, 2 godzinach, 6 godzinach, 12 godzinach
i 24 godzinach od zdarzenia (8 prób). Odpowiedź `429` z `Retry-After` jest respektowana. Po 10 nieudanych dostarczeniach z rzędu
kanał zostaje wyłączony, a właściciele dostają e-mail; włącz go ponownie na stronie. Kanały Slack i Discord są
wyłączane od razu, gdy miejsce docelowe już nie istnieje (kanał został zarchiwizowany lub webhook usunięty), a Telegram, gdy bot
został zablokowany lub usunięty z grupy. Ostatnie 50 dostarczeń kanału, wraz z kodem odpowiedzi, znajdziesz na stronie
i pod `GET /v1/notification-channels/{id}/deliveries`; nieudane dostarczenie można wysłać ponownie.

## Adresy webhooków

Adres URL musi zaczynać się od `https://`, nie może zawierać nazwy użytkownika ani hasła, musi używać portu 443 lub 1024-65535 i wskazywać wyłącznie na publiczne
adresy. Jest to sprawdzane przy dodawaniu webhooka i ponownie przed każdym żądaniem, a żądanie trafia pod ten
adres, który został sprawdzony.

## Podłączanie Slacka, Discorda lub Telegrama

- **Slack:** w Slacku utwórz webhook przychodzący dla kanału (aplikacja z włączoną funkcją Incoming Webhooks), skopiuj jego
  adres URL i wklej go na stronie w sekcji **Slack**.
- **Discord:** w ustawieniach kanału, **Integracje**, **Webhooki**, utwórz webhook, skopiuj jego adres URL i wklej go w sekcji
  **Discord**.
- **Telegram:** wybierz **Podłącz** w sekcji **Telegram**. Link otwiera bota Figala; naciśnij **Start** (lub wybierz grupę,
  do której chcesz dodać bota). Link jest ważny przez 30 minut i działa raz.
