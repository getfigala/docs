---
description: Eksport projektu Figala i przejście do innego dostawcy, na własną infrastrukturę albo odejście z usunięciem danych (akt w sprawie danych UE): zawartość i formaty eksportu, polecenia przywracania, kroki zmiany dostawcy, znane ograniczenia i otwarte interfejsy.
nav: Eksport i zmiana dostawcy
updated: 2026-12-16
source: export.md
source_hash: 410d75b6dd95b012
translation: machine
---
# Eksport i zmiana dostawcy

Wszystko, co uruchamiasz w Figala, możesz zabrać bezpłatnie, w dowolnym momencie i bez uprzedzenia. Ta strona to plan wyjścia
zgodny z aktem w sprawie danych UE (rozporządzenie (UE) 2023/2854, art. 25 i 26): procedura, narzędzia, formaty, znane
ograniczenia i sposób oszacowania czasu. Kwestie umowne opisują [Warunki zmiany dostawcy i eksportu](/legal/switching).

## Uruchom eksport

Jeden eksport zawiera cały projekt: każdą bazę danych, każdy wolumin, każdą zmienną, ustawienia i ostatnio przesłany kod źródłowy.

| Gdzie | Jak |
|---|---|
| Panel | w projekcie Settings, Export |
| CLI | `figala export --download ./export` (czeka, a potem zapisuje wszystkie części w folderze) |
| API | `POST /v1/projects/{id}/export`, potem `GET /v1/exports/{id}`, aż `status` będzie miał wartość `ready` |
| MCP | `export_project` |

Eksport mogą uruchomić tylko właściciele i administratorzy, ponieważ zawiera wszystkie sekrety. Części są składane ze świeżych migawek
i można je pobierać przez 7 dni. `GET /v1/exports/{id}` zwraca podpisany link do każdej gotowej części, ważny przez godzinę;
każde żądanie zwraca nowe linki i jest zapisywane w dzienniku audytu.

## Co zawiera eksport

| Ścieżka w eksporcie | Zawartość | Format i standard | Przywracanie |
|---|---|---|---|
| `figala.toml` | usługi, bazy danych, woluminy, magazyn plików, ustawienia e-maila aplikacji | TOML 1.0; schemat opisuje [figala.toml](/docs/figala-toml) | odczytuje go `figala deploy`; możesz też przełożyć go na konfigurację nowej platformy |
| `variables.json` | zmienne wszystkich zakresów, razem z sekretami | JSON (RFC 8259) | zaimportuj do magazynu sekretów nowej platformy |
| `env/<service>.env` | rozwiązane zmienne środowiska uruchomieniowego każdej usługi | dotenv (`KEY=value`, jedna na wiersz) | `--env-file` w Dockerze albo wczytaj plik w powłoce (source) |
| `databases/<name>.dump` | baza danych Postgres | zrzut Postgres w formacie custom | `pg_restore --no-owner --dbname=<target> databases/<name>.dump` |
| `databases/<name>.sql.gz` | baza danych MariaDB | zrzut SQL, gzip | `gunzip -c databases/<name>.sql.gz \| mariadb <target>` |
| `databases/<name>.rdb` | baza danych Valkey | plik RDB (Valkey i Redis) | przed uruchomieniem umieść go w katalogu danych jako `dump.rdb` |
| `volumes/<name>.tar.gz` | wolumin | tar, gzip | `tar -xzpf volumes/<name>.tar.gz -C <target>` (przy uruchomieniu jako root właściciele i uprawnienia zostają zachowane) |
| `file-storage/<bucket>.json` | lista obiektów w każdym buckecie | JSON | skopiuj obiekty za pomocą klucza S3 bucketa (poniżej) |
| `source/` | ostatnio przesłany kod źródłowy każdej usługi | pliki w postaci, w jakiej zostały przesłane | zbuduj go na nowej platformie; kod z GitHub pozostaje w twoim repozytorium |
| `manifest.json`, `README.md` | części wraz z ich rozmiarami, opisane powyżej kroki | JSON, Markdown | |

Obiekty z magazynu plików nie są kopiowane do eksportu: pozostają w buckecie do momentu usunięcia konta, a
kopiujesz je bezpośrednio dowolnym narzędziem S3. Klucz bucketa pobierzesz przez `GET /v1/buckets/{id}/credentials`, a następnie na przykład:

```bash
rclone copy figala:<bucket> ./files   # an rclone remote of type s3, provider Cloudflare, with the key and the endpoint
```

## Co jeszcze możesz zabrać

| Dane | Jak |
|---|---|
| Obraz kontenera działającej wersji | na życzenie, bezpłatnie: napisz na support@figala.dev, podając projekt i usługę. Otrzymasz archiwum obrazu OCI (OCI Image Format Specification), które możesz wczytać poleceniem `docker load`, `podman load` lub `skopeo copy oci-archive:...` |
| Logi aplikacji, buildów i wdrożeń | `GET /v1/services/{id}/logs`, `GET /v1/builds/{id}/logs` (w okresie przechowywania przewidzianym w planie) |
| Historia wdrożeń, zużycie, domeny, członkowie i role, ustawienia powiadomień, dziennik audytu | przez API, w formacie JSON ([API](/docs/api)) |
| Dziennik dostarczania e-maili aplikacji i lista wykluczeń | `GET /v1/projects/{id}/mail/log`, `GET /v1/projects/{id}/mail/suppressions` |
| Faktury | PDF, na stronie Billing |

Nie można wyeksportować danych, które dotyczą wyłącznie wewnętrznego funkcjonowania platformy: wewnętrznych logów i metryk
własnych komponentów platformy, konfiguracji naszej infrastruktury, naszych reguł wykrywania nadużyć ani naszego oprogramowania. Klucze
prywatne, którymi podpisywane są e-maile twojej aplikacji, pozostają u nas; nowy dostawca tworzy własne.

## Zmiana dostawcy lub odejście

Użyj opcji zmiany dostawcy w formularzu wypowiedzenia (Billing, End contracts here),
`POST /v1/orgs/{org}/cancellations` z `switching` albo napisz na legal@figala.dev. Działa to dla całej subskrypcji lub
dla jednego projektu.

```bash
curl -X POST https://api.figala.dev/v1/orgs/$ORG/cancellations -H "authorization: Bearer $FIGALA_TOKEN" \
  -H "content-type: application/json" -d '{
    "scope": "subscription", "name": "Ada Example", "confirmation_email": "ada@example.com",
    "switching": { "kind": "provider", "destination": "Example Cloud", "transitional_days": 30 }
  }'
```

| `kind` | Co się dzieje |
|---|---|
| `provider` | przejście do innego dostawcy: okres wypowiedzenia (reszta opłaconego cyklu, maksymalnie dwa miesiące, także przy rozliczeniu rocznym), a potem wybrany przez ciebie okres przejściowy (0-30 dni) według zwykłej opłaty |
| `on_premises` | przeniesienie na własną infrastrukturę: tak samo jak `provider` |
| `erase` | odejście bez zmiany dostawcy: umowa kończy się z upływem okresu wypowiedzenia, a dane są usuwane zaraz potem (na życzenie można je przywrócić przez 7 dni); z `keep_data: true` pozostają zamiast tego do pobrania przez 76 dni |

W trakcie zmiany dostawcy:

- **Zmiana dostawcy zakończona:** `POST /v1/orgs/{org}/cancellations/{id}/completed` albo przycisk na stronie Billing. Umowa
  kończy się wtedy najszybciej, jak to możliwe: z upływem okresu wypowiedzenia albo około godzinę później, jeśli ten już minął.
- **Niezakończona:** `POST /v1/orgs/{org}/cancellations/{id}/not-completed`. Umowa trwa dalej według zwykłej opłaty, dopóki
  nie wyślesz nowego zawiadomienia o zmianie dostawcy; nic się nie zatrzymuje i nic nie jest usuwane. Napisz na support@figala.dev, co się zablokowało.
- **Więcej czasu:** `POST /v1/orgs/{org}/cancellations/{id}/transition` z `ends_at`. Okres przejściowy można jednorazowo przedłużyć, maksymalnie o 12
  miesięcy, i skrócić do końca okresu wypowiedzenia, najpóźniej na godzinę przed końcem.
- Bez wiadomości od ciebie zmiana dostawcy jest uznawana za zakończoną z końcem okresu przejściowego; siedem dni wcześniej zapytamy cię o to e-mailem.

Po zakończeniu umowy opłaty uiszczone już za czas po jej zakończeniu zwracamy na podstawie faktury korygującej. Projekt po zmianie dostawcy nie
wraca do darmowego planu, chyba że ustawisz `stay_free: true`; zostaje zatrzymany, a jego dane można eksportować przez 76 dni. Potem
dane są usuwane; na życzenie można je przywrócić przez kolejne 7 dni, a następnie są trwale usuwane, łącznie z kopiami zapasowymi, co
potwierdzamy e-mailem. Faktury przechowujemy zgodnie z wymogami prawa.

## Procedura

1. **Przygotuj platformę docelową.** Utwórz usługi, bazy danych i buckety na nowej platformie; `figala.toml` wymienia wszystko, czego potrzebujesz.
2. **Eksport próbny.** Wykonaj jeden eksport odpowiednio wcześnie: `manifest.json` pokazuje rozmiar każdej części, a eksport pokazuje, ile trwał.
   To twoje oszacowanie czasu dla ostatecznego eksportu.
3. **Najpierw skonfiguruj e-mail.** E-mail aplikacji przestaje działać, gdy rekordy twojej domeny przestają na nas wskazywać: skonfiguruj nowego nadawcę,
   zanim przeniesiesz domenę.
4. **Zatrzymaj zapisy, wykonaj eksport końcowy.** Eksport to migawka: tego, co aplikacja zapisze po nim, w eksporcie nie ma. Przełącz aplikację
   w tryb konserwacji albo przeskaluj ją do zera (`figala scale 0 --service <service>`), a potem wyeksportuj ponownie.
5. **Przywróć dane** poleceniami z tabeli powyżej i skopiuj magazyn plików.
6. **Przenieś domeny.** Dzień wcześniej obniż TTL rekordu DNS; resolwery mogą używać starego adresu, dopóki nie wygaśnie stary TTL.
7. **Daj nam znać**, że zmiana dostawcy została zakończona.

## Szacowanie czasu

Czas to głównie rozmiar danych podzielony przez prędkość najwolniejszego ogniwa: naszego eksportu, twojego pobierania i
przywracania na platformie docelowej. `manifest.json` w eksporcie podaje rozmiar każdej części, a eksport próbny pokazuje czas trwania
po naszej stronie (`started_at` i `finished_at` z `GET /v1/exports/{id}`). Czas przywracania Postgres zależy od indeksów; `pg_restore --jobs=<n>` przywraca tabele równolegle. Przy dużym
magazynie plików najszybciej jest kopiować obiekty bezpośrednio z bucketa poleceniem `rclone copy --transfers=<n>`.

## Usuwanie projektu i jego przywracanie

Usunięcie projektu (`figala projects delete <project> --yes`, `DELETE /v1/projects/{id}`) natychmiast zatrzymuje jego aplikacje i usuwa
jego publiczne adresy, własne domeny, domeny e-maila aplikacji i dane uwierzytelniające SMTP. Jego woluminy, bazy danych, magazyn plików,
zmienne, obrazy i kopie zapasowe są przechowywane przez 7 dni i w tym czasie projekt można przywrócić:

```sh
figala projects deleted                 # the restorable projects and until when
figala projects restore <project>       # POST /v1/deleted-projects/{id}/restore
```

Przywrócony projekt ma dane z chwili usunięcia, a jego aplikacje uruchamiają się ponownie. Dodaj ponownie jego własne domeny
(`figala domains add <host>`; przez 30 dni pozostają zarezerwowane dla twojej organizacji), a także domeny e-maila aplikacji i dane uwierzytelniające
SMTP. Płatny projekt pozostaje płatny, jeśli jego opłacony okres jeszcze się nie skończył; w przeciwnym razie wraca do darmowego planu, jeśli się w nim
mieści, albo pozostaje zatrzymany, dopóki ponownie nie zamówisz planu.

Po 7 dniach projekt jest trwale usuwany, łącznie z kopiami zapasowymi. Aby usunąć go natychmiast, bez 7 dni oczekiwania:
`figala projects delete <project> --erase-now --yes` (`DELETE /v1/projects/{id}?erase=now`), a dla projektu już
usuniętego `figala projects erase <project> --yes` (`POST /v1/deleted-projects/{id}/erase`). Jego przestrzeń nazw, woluminy i
bazy danych znikają w ciągu kilku minut, magazyn plików i kopie zapasowe w ciągu godziny, a obrazy w ciągu doby. Tej operacji nie można cofnąć.

Usuniętą usługę również można przywrócić przez 7 dni, razem z jej woluminem i adresem: `figala services deleted`, a następnie
`figala services restore <name>` (`POST /v1/services/{id}/restore`).

## Otwarte interfejsy i standardy

| Interfejs | Specyfikacja |
|---|---|
| REST API | OpenAPI 3.1, `https://api.figala.dev/v1/openapi.json` |
| Postgres | protokół frontend/backend PostgreSQL, standardowi klienci i `pg_dump` |
| MariaDB | protokół klient/serwer MariaDB, standardowi klienci |
| Magazyn plików | API Amazon S3 (podzbiór obsługiwany przez Cloudflare R2) |
| E-mail aplikacji | SMTP (RFC 5321) z TLS |
| Obrazy kontenerów | specyfikacje OCI Image Format i OCI Distribution |
| Pliki danych | JSON (RFC 8259), TOML 1.0, tar i gzip (RFC 1952), dotenv |

Wszystkie są otwarte i bezpłatne, zarówno dla ciebie, jak i dla dostawcy, do którego przechodzisz.
