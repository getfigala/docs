---
description: Uruchom własną analitykę internetową Umami na serwerach w UE: czego potrzebuje, ile kosztuje w porównaniu z Umami Cloud i PikaPods, konfiguracja, która wdraża ją na Figala, i jak działa w planie darmowym.
nav: Hosting Umami
updated: 2026-12-24
source: choose/host-umami.md
source_hash: b7a693a834197d4b
translation: machine
---
# Hosting Umami na europejskim serwerze

**Krótka odpowiedź.** Umami to analityka internetowa bez plików cookie, na licencji MIT. Własna kopia potrzebuje jednego kontenera z około
512 MB pamięci i bazy danych PostgreSQL. Na Figala szablon uruchamia jedno i drugie na serwerach w Niemczech w około dwie minuty.
Plan darmowy wystarczy do wypróbowania i dla strony z niewielką liczbą odwiedzających; dla strony, na której polegasz, wybierz Pro, 12 € miesięcznie, gdzie Umami
nigdy nie zasypia i ma własną domenę. Umami Cloud to dobry wybór, jeśli nie chcesz samodzielnie aktualizować Umami, a PikaPods jest
tańsze, jeśli sam zadbasz o kopie zapasowe.

Autorem tej strony jest Figala. Fakty o Umami pochodzą z jego dokumentacji i kodu źródłowego, a ceny z własnych stron
dostawców, odczytanych 24 grudnia 2026 i wymienionych w sekcji [Źródła](sources.md#host-umami).

## Czego potrzebuje Umami

| Co jest potrzebne | Dlaczego |
|---|---|
| Kontener z około 512 MB pamięci | skrypt śledzący, adres zbierający dane i pulpit to jeden program |
| PostgreSQL 12.14 lub nowszy | Umami 3 obsługuje tylko PostgreSQL |
| Stały `APP_SECRET` | podpisuje logowania i służy do tworzenia anonimowych numerów sesji; bez niego Umami się nie uruchamia |
| `TWO_FACTOR_ENCRYPTION_KEY` | tylko do logowania z drugim składnikiem |
| Publiczny adres HTTPS | każda podstrona Twojej witryny ładuje z niego skrypt i wysyła na niego dane o wizytach |

Umami nie potrzebuje woluminu ani usługi e-mail.

## Ile to kosztuje

Miesięcznie, bez VAT, za jedno Umami i jego bazę danych:

| Gdzie | Cena | Co warto wiedzieć |
|---|---|---|
| **Figala** Free | 0 € | zasypia, gdy nie ma odwiedzających ([co to oznacza](#what-the-free-plan-does-with-it)); baza danych 500 MB, codzienna kopia zapasowa przechowywana 3 dni |
| **Figala** Pro | 12 € | nigdy nie zasypia, własna domena; Postgres można cofnąć do dowolnej sekundy z ostatnich 14 dni |
| **Umami Cloud** Hobby | $0 | 1 witryna, 100,000 zdarzeń miesięcznie, dane przechowywane 6 miesięcy |
| **Umami Cloud** Pro | $20 | 20 witryn, 1 milion zdarzeń miesięcznie, dane przechowywane 2 lata |
| **PikaPods** | od $2.75 | aktualizacje w cenie; nocne kopie zapasowe trafiają do magazynu S3, który zapewniasz we własnym zakresie |
| **Sliplane** serwer Starter | 9 € | własny kontener Postgres na tym samym serwerze, bez zarządzanych kopii zapasowych |

Umami Cloud i PikaPods oferują zarówno region w UE, jak i w USA. Własne Umami nie ma limitu liczby witryn ani czasu
przechowywania danych; limitem jest rozmiar bazy danych.

## Wdrożenie na Figala

Szablon znajduje się pod adresem [figala.dev/templates/umami](https://figala.dev/templates/umami). Za pomocą CLI:

```bash
npm i -g figala
figala login
figala templates deploy umami
```

Możesz też poprosić swojego agenta:

<!-- prompt -->

> Wdróż szablon Umami na Figala z bazą danych Postgres i podaj mi adres.

<!-- /prompt -->

Oto zawartość szablonu, jeśli wolisz trzymać go we własnym repozytorium:

```toml
[services.umami]
type = "image"
image = "ghcr.io/umami-software/umami:3.5.1"
primary = true
port = 3000
health = "/api/heartbeat"
size = "512mb"

[services.umami.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
APP_SECRET = { generate = "secret" }
TWO_FACTOR_ENCRYPTION_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

Oba sekrety są generowane raz i pozostają takie same przy każdym wdrożeniu. Gdy mierzyliśmy ten szablon, Umami działało na żywo po
98 sekundach, z utworzonymi tabelami.

Następnie:

1. Otwórz adres. **Dopóki nie udostępnisz go wszystkim, widzi go tylko Twoja organizacja w Figala:** nowe Umami ma
   powszechnie znane dane logowania `admin` / `umami` i przy pierwszym logowaniu prosi o nowe hasło.
2. Ustaw adres jako publiczny na stronie projektu lub poleceniem `figala protection off`. Dopiero potem odwiedzający Twoją witrynę
   mogą załadować skrypt.
3. W Umami dodaj swoją witrynę i skopiuj jej kod śledzenia do sekcji `<head>` swoich stron:

```html
<script defer src="https://stats.example.com/script.js" data-website-id="the-id-from-umami"></script>
```

`defer` ma znaczenie: Twoja strona nigdy nie czeka na statystyki.

## Jak Umami działa w planie darmowym

W planie darmowym aplikacja zasypia po 15 minutach bez odwiedzających, a razem z nią jej baza danych. Dla analityki oznacza to, że:

- **Pierwsza wizyta po okresie ciszy wybudza Umami.** Żądanie skryptu czeka, aż Umami odpowie, maksymalnie 60 sekund.
  Twoja strona na to nie czeka, ale odwiedzający, który wyjdzie wcześniej, nie zostanie policzony.
- **Wyszukiwarki i boty go nie wybudzają.** Umami również ich nie liczy.
- **Witryna, która stale ma odwiedzających, nie pozwala Umami zasnąć.** Wszystkie darmowe aplikacje jednego konta dzielą 750 godzin aktywności miesięcznie, czyli nieco
  więcej, niż jedna aplikacja potrzebuje na cały miesiąc.
- **Po 7 dniach bez żadnego odwiedzającego projekt zostaje wstrzymany.** Uruchamiasz go ponownie w panelu; dane pozostają.
- 10 GB ruchu miesięcznie.

Jeśli brakująca wizyta jest problemem, użyj planu Pro.

## Prywatność

Umami nie zapisuje w przeglądarce żadnych plików cookie. Na Figala działa w Norymberdze w Niemczech, a codzienne kopie zapasowe są w magazynie plików w UE.
Każde żądanie przechodzi przez sieć Cloudflare, firmy amerykańskiej, tak jak w przypadku każdej aplikacji na Figala;
strona [Zaufanie](https://figala.dev/trust) wymienia zaangażowane firmy. Dokumentacja Umami mówi, że zgodność z
RODO zależy od tego, jak skonfigurujesz Umami i jak go używasz, a konieczność wyświetlania informacji o plikach cookie zależy od reszty Twojej witryny.

Umami odczytuje adres i kraj odwiedzającego z nagłówków dodawanych przez Cloudflare, więc statystyki krajów
nie wymagają żadnej konfiguracji.

## Przeniesienie istniejącego Umami

Z własnego serwera, jeśli działa na nim Umami 2 lub 3 z PostgreSQL:

1. Ustaw stary sekret w nowym Umami poleceniem `figala env set APP_SECRET`, aby logowania pozostały ważne, a
   odwiedzający, którzy już byli na stronie, nie zostali policzeni jako nowi. Jeśli stare Umami nigdy nie miało `APP_SECRET`, jego wartością jest stary `DATABASE_URL`.
2. Skopiuj bazę danych. `--clean --if-exists` zastępuje puste tabele utworzone przez nowe Umami:

   ```bash
   pg_dump --no-owner --no-acl --clean --if-exists -f dump.sql "<the old connection string>"
   figala db shell -- -f dump.sql
   ```

3. Uruchom Umami ponownie poleceniem `figala restart`. Przy starcie aktualizuje ono tabele ze starszej wersji.
4. Zmień adres skryptu w swojej witrynie. Z własną domeną w planie Pro możesz zachować stary adres i przenieść tylko
   rekord DNS.

Umami 1 i MySQL wymagają wcześniej dodatkowego kroku; dokumentacja Umami opisuje oba przypadki. Z Umami Cloud możesz pobrać każdą witrynę
jako pliki CSV, ale dokumentacja Umami opisuje import tylko do Umami Cloud, więc we własnym Umami liczenie zaczyna się od nowa.

## Kiedy Figala nie jest właściwym miejscem

- **Chcesz, aby Umami aktualizował ktoś inny.** Umami Cloud i PikaPods robią to za Ciebie. Na Figala samodzielnie zmieniasz wersję.
- **Szukasz najniższej ceny i masz własny magazyn na kopie zapasowe.** PikaPods jest tańsze.
- **Nie może być zaangażowana żadna firma amerykańska.** Na Figala ruch przechodzi przez Cloudflare.

## Pytania

### Dlaczego niektórzy odwiedzający się nie pojawiają?

Programy blokujące reklamy blokują `script.js` i `/api/send` pod wieloma adresami. Umami może używać innych nazw: ustaw `TRACKER_SCRIPT_NAME` i
`COLLECT_API_ENDPOINT`, wdróż aplikację i zmień kod śledzenia. Pomaga też adres we własnej domenie.

### Jak zaktualizować Umami?

Zmień wersję w `image` i wdróż aplikację. Umami aktualizuje swoje tabele przy starcie. Najpierw przeczytaj informacje o nowej wersji; jeśli
coś pójdzie nie tak, przywróć bazę danych do minuty sprzed aktualizacji i wróć do poprzedniej wersji.

### Czy asystent AI może odczytywać moje statystyki?

Umami ma oficjalny serwer MCP tylko do odczytu dla klientów takich jak Claude, ChatGPT i Cursor.

### Czy baza danych rośnie bez końca?

Tak, Umami przechowuje wszystko, dopóki tego nie usuniesz. `figala db shell` otwiera bazę danych, jeśli chcesz usunąć stare zdarzenia.
