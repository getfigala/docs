---
description: Wszystkie limity Figala w jednym miejscu, uczciwie: edge, sandbox, buildy, pamięć, bazy danych, logi, e-mail, nazwy i to, czego Figala nie robi.
updated: 2026-12-08
source: limits.md
source_hash: b5a93828f936e12d
translation: machine
---
# Limity

Czego Figala nie potrafi i w jakich liczbach musi zmieścić się twoja aplikacja. Limity, które rosną wraz z planem, znajdziesz na
[stronie z cennikiem](https://figala.dev/pricing.md). Ta strona wymienia te, które obowiązują wszędzie, oraz to, co zrobić z każdym z nich.

## Żądania (edge)

Każde żądanie przechodzi przez edge Cloudflare i Cloudflare Tunnel do serwerów w Norymberdze.

| Co | Limit | Co zrobić |
|---|---|---|
| Treść żądania | 100 MB | Duże pliki wysyłaj bezpośrednio do [magazynu plików](storage.md#large-uploads) przez wstępnie podpisany URL. |
| Czas do pierwszego bajtu odpowiedzi | 125 sekund | Przesyłaj odpowiedź strumieniowo albo przenieś pracę do [zadania](cli.md#figala-job) lub workera i odpytuj o wynik. |
| SSE i WebSocket | pozostają otwarte, ale wysyłaj heartbeat co najmniej co 30 sekund | Bezczynne połączenie zostaje zamknięte przez edge. |
| Ciasteczka pod `figala.app` | nie są izolowane między aplikacjami | `figala.app` nie jest jeszcze na Public Suffix List: nigdy nie ustawiaj ciasteczka na samej domenie `figala.app`, a dla aplikacji z logowaniem lub płatnościami używaj własnej domeny. |
| Adres odwiedzającego | `CF-Connecting-IP` | Pierwszy wpis w `X-Forwarded-For` zapisuje odwiedzający, więc może on zostać sfałszowany. |

## Sandbox

Aplikacje i buildy działają pod kontrolą gVisor, sandboxa między twoim kodem a jądrem serwera.

- **Brak surowego ICMP**: `ping` nie działa z aplikacji (sprawdzanie dostępności przez HTTP działa).
- **Brak Dockera wewnątrz aplikacji**, brak uprzywilejowanych kontenerów, brak modułów jądra.
- **Połączenia wychodzące obsługują tylko IPv4**, a porty 25, 465 i 587 są zamknięte w stronę internetu: pocztę wysyłaj przez
  [e-mail aplikacji](email.md) albo przez HTTP API dostawcy.
- **Pamięć to twardy limit.** Po jego przekroczeniu aplikacja jest restartowana (`deploy.oom`), a faktura nigdy nie rośnie.
- **Obrazy budowane dla musl (Alpine) działają wolniej** pod gVisor niż obrazy z glibc (Debian, Ubuntu): wybieraj obraz bazowy z glibc.

## Buildy

| Co | Limit |
|---|---|
| Maszyna | 2 vCPU i 2 GiB pamięci na build; build, który potrzebuje więcej, kończy się błędem `build.oom` |
| Czas | 15 minut (`build.timeout`) |
| Przesyłane pliki (`figala deploy`) | 100 MB po spakowaniu, 1 GB po rozpakowaniu, 100 000 plików |
| Przesłane pliki czekają | 24 godziny na swój build |
| Minuty buildów i równoczesne buildy | zależnie od planu |

Pamięć podręczna zależności przyspiesza kolejny build. Pierwszy build projektu odbywa się na zimno.

## Usługi

- **Pamięć** jest współdzielona przez usługi projektu i liczona jako rozmiar × liczba instancji, w ramach planu (darmowy 512 MB, Pro
  1 GB, Business 4 GB, czyli na przykład dwie instancje po 2 GB). Usługa może mieć `256mb`, `512mb`, `1gb`, `2gb` lub `4gb` (`size` w `figala.toml`).
- **0-10 instancji** na usługę (`replicas`). Bez tego ustawienia decyduje plan: w planie Business, w środowisku produkcyjnym,
  usługa typu web, static lub image bez woluminu działa w **2 instancjach na osobnych maszynach**, a wszystko inne w 1
  (podglądy, workery, crony, usługi z woluminem, każdy inny plan). `replicas = 1` uruchamia jedną instancję. Usługa z woluminem
  ma jedną instancję, a nowa wersja zastępuje ją po krótkim zatrzymaniu.
- **Harmonogramy cron** mają pięć pól i są w UTC.
- **Zadania jednorazowe**: najwyżej trzy jednocześnie na projekt, każde najwyżej przez godzinę.
- **Jeden region**: Norymberga, Niemcy. Nie ma drugiego regionu ani funkcji edge.

## Dane

- **Jedna baza danych na środowisko** (Postgres; MariaDB i Valkey od planu Pro). Przywracanie do punktu w czasie działa
  tylko dla Postgres. MariaDB przywraca ostatni dzienny zrzut, a Valkey ostatni cogodzinny snapshot.
- **Bazy danych podglądów** startują puste i nie mają kopii zapasowych.
- **Pięć bucketów** na projekt.
- **Logi** są przechowywane 30 dni; w darmowym planie można przeszukiwać ostatni dzień. Po przekroczeniu miesięcznego wolumenu logów z planu zachowywana jest jedna linia na dziesięć,
  aż do końca miesiąca. Aplikacja działa dalej.

## E-mail

Wyłącznie wiadomości transakcyjne: bez skrzynek pocztowych, bez przekierowań, bez newsletterów i masowej wysyłki. Jeden odbiorca na wiadomość, najwyżej 10 MB
na wiadomość, a miesięczna liczba wiadomości zależy od planu. [E-mail aplikacji](email.md#limits).

## Nazwy

- Nazwa projektu ma 3-24 znaki, a nazwa usługi i bazy danych 1-20: `[a-z0-9-]`, zaczyna się od litery i nie zawiera
  `--`. Nazwa jest unikalna na całej platformie Figala, bo jest częścią adresu.
- Nazwy takie jak `www`, `api`, `app`, `admin`, `status`, `mail`, `docs` są zarezerwowane. Zarezerwowana jest też każda nazwa usługi, która zaczyna się
  od `pg-`.

## Wsparcie

Wsparcie e-mailowe: pisz na `support@figala.dev` z adresu swojego konta Figala (po nim rozpoznawany jest plan).
Plany Pro, Studio i Agency dostają odpowiedź w ciągu 1 dnia roboczego, a Business w ciągu 4 godzin roboczych i z pierwszeństwem w
kolejce. Godziny robocze to poniedziałek-piątek, 9:00-17:00 czasu węgierskiego (Europe/Budapest), z wyjątkiem węgierskich świąt państwowych.
Jeden dzień roboczy to 8 godzin roboczych. Darmowy plan nie obejmuje wsparcia e-mailowego: pomagają dokumentacja i wyjaśnienie błędu
(`figala deploy` wyświetla je, gdy wdrożenie się nie powiedzie; przez MCP służy do tego `explain_failure`). Płatna pomoc eksperta jest dostępna w panelu, obok nieudanego wdrożenia.

Na stronie nieudanego wdrożenia panel może też zapytać system AI, dlaczego wdrożenie się nie powiodło. Ta funkcja jest oznaczona jako AI, a
model językowy (Anthropic, w Stanach Zjednoczonych) otrzymuje koniec logów wdrożenia, czyli ostatnie 100 linii z usuniętymi sekretami twojego
projektu, oraz diagnozę opartą na regułach. Odpowiada w twoim języku i może się mylić. Jedna odpowiedź na
wdrożenie, najwyżej 10 miesięcznie na organizację bez subskrypcji i 50 z subskrypcją. Licznik zeruje się 1. dnia
miesiąca (UTC). Agenci korzystają z opartego na regułach `explain_failure`, bo sami są modelami językowymi.

## Czego Figala nie robi

GPU i uruchamianie modeli AI, funkcje edge, kontenery Windows, skrzynki pocztowe i przekierowanie poczty, zarządzanie twoją strefą DNS
oraz telefoniczne wsparcie 24/7. Figala nie kupuje jeszcze domen w twoim imieniu.
