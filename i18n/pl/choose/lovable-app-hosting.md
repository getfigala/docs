---
description: Samodzielny hosting aplikacji utworzonej w Lovable: co Lovable pozwala zabrać ze sobą, co się zmienia w przypadku starszych aplikacji React i Vite oraz nowszych aplikacji TanStack Start i co dzieje się z Supabase.
nav: Hosting aplikacji Lovable
updated: 2026-12-23
source: choose/lovable-app-hosting.md
source_hash: ad51219a6db8969e
translation: machine
---
# Samodzielny hosting aplikacji utworzonej w Lovable

**Krótka odpowiedź.** Kod i dane aplikacji Lovable należą do ciebie, a Lovable opisuje w dokumentacji, jak uruchomić je gdzie indziej. Najpierw zsynchronizuj projekt
z GitHub. Starsza aplikacja React i Vite to folder plików statycznych, który obsłuży dowolny hosting statyczny; nowsza aplikacja TanStack Start
potrzebuje hostingu, na którym działa Node. Pracy wymaga kwestia backendu: zostawić Supabase czy przenieść tabele do zwykłej bazy Postgres
i umieścić przed nią mały serwer. Agent potrafi zrobić jedno i drugie na podstawie jednego zdania.

Autorem tej strony jest Figala. Informacje o Lovable pochodzą z jego dokumentacji, odczytanej 23 grudnia 2026, i są wymienione
w sekcji [Źródła](sources.md#host-a-lovable-app).

## Jaki rodzaj aplikacji masz

| | Starsze aplikacje | Nowsze aplikacje |
|---|---|---|
| Framework | React z Vite | TanStack Start |
| Wynik buildu | pliki statyczne w `dist/` | serwer i pliki statyczne |
| Gdzie może działać | dowolny hosting statyczny lub CDN | hosting, który uruchamia serwer Node lub kontener |
| Jak rozpoznać | `package.json` zawiera `vite` i nie zawiera `@tanstack/react-start` | `package.json` zawiera `@tanstack/react-start` |

## Dwa sposoby przeniesienia

**Tylko aplikacja.** Supabase lub wbudowany backend Lovable zostaje tam, gdzie jest. Przenosisz hosting, domenę i wdrożenia.
To szybkie: build potrzebuje tych samych zmiennych `VITE_` co wcześniej.

**Aplikacja i dane.** Tabele trafiają do bazy Postgres, nad którą masz kontrolę, a aplikacja odczytuje je przez własny serwer. To więcej pracy,
ponieważ w wielu aplikacjach Lovable przeglądarka komunikuje się z Supabase bezpośrednio. Do zastąpienia są następujące części:

| W aplikacji Lovable | Bez Supabase |
|---|---|
| `supabase.from("todos").select()` w przeglądarce | trasa twojego serwera, która wykonuje zapytanie |
| Row-level security (zabezpieczenia na poziomie wierszy) jako jedyna ochrona | sprawdzenie zalogowanego użytkownika w tej trasie |
| Supabase Auth | biblioteka logowania w twojej aplikacji, na przykład Better Auth |
| Supabase Storage | magazyn plików z klientem S3 |
| Funkcje edge | trasy serwera |
| `supabase/migrations` | ten sam SQL, bez części `auth.` i `storage.` |

Jeśli twoja aplikacja używa jednocześnie Auth, Storage, Realtime i funkcji edge, pozostanie przy Supabase oznacza mniej pracy, a jest to dobry
produkt. Przenieś dane, jeśli potrzebujesz właśnie tabel albo jeśli wszystko musi być u jednego dostawcy w UE.

## Ile to kosztuje

| | Cena za miesiąc |
|---|---|
| **Figala** Free | 0 €: aplikacja i baza Postgres z codziennymi kopiami zapasowymi pod adresem `<name>.figala.app`; aplikacja usypia, gdy nikt jej nie odwiedza |
| **Figala** Pro | 12 € bez VAT: własna domena, aplikacja zawsze aktywna, Postgres z przywracaniem do dowolnej sekundy z ostatnich 14 dni, e-mail z aplikacji |
| **Hosting statyczny** dla starszej aplikacji | często bezpłatny; backend jest osobno |

## Przeniesienie przez agenta

Sklonuj repozytorium, z którym synchronizuje się Lovable, otwórz je w Claude Code, Cursor lub Codex i podaj jedno z tych poleceń:

<!-- prompt -->

> Przeczytaj https://figala.dev/agents.md i opublikuj tę aplikację na platformie Figala. Zostaw Supabase bez zmian.

<!-- /prompt -->

<!-- prompt -->

> Przeczytaj https://figala.dev/agents.md i opublikuj tę aplikację na platformie Figala. Przenieś tabele z Supabase do bazy danych Postgres
> na platformie Figala i powiedz mi, co jeszcze korzystało z Supabase.

<!-- /prompt -->

Drugie polecenie zmierzyliśmy cztery razy z Claude Code na małej aplikacji z listą zadań (React, Vite, jedna tabela w `supabase/migrations`).
Każda próba zakończyła się działającą aplikacją online i tabelą w bazie Postgres na platformie Figala. Trwało to od 8 do 14 minut, a jedynym krokiem dla
człowieka był link do logowania. Agent napisał mały serwer Node do obsługi plików i zapytań oraz przepisał migrację.
Aplikacja z logowaniem i przesyłaniem plików zajmuje więcej czasu i trzeba ją przetestować.

## Ręcznie

1. W Lovable podłącz projekt do GitHub i sklonuj repozytorium.
2. Uruchom go na swoim komputerze: `npm ci`, `npm run build`. Jeśli to się nie powiedzie, nie powiedzie się na żadnym hostingu.
3. Wdróż folder: `npx figala deploy`. 23 grudnia 2026 wypróbowaliśmy oba rodzaje bez żadnej konfiguracji: aplikacja Vite została
   zbudowana i była serwowana jako strona statyczna, a nowa aplikacja TanStack Start działała na własnym serwerze Node.
4. Ustaw zmienne, których potrzebuje build, `figala env set VITE_SUPABASE_URL=…`, i wdróż ponownie: zmienna `VITE_` jest
   zapisywana w plikach podczas buildu.
5. Aby przenieść dane, skopiuj bazę danych Postgres zgodnie z opisem na stronie [Migracja z innej platformy](../migrate.md).
6. W Supabase dodaj nowy adres do dozwolonych adresów przekierowania, w przeciwnym razie logowanie wróci do starego adresu.
7. Gdy wszystko działa, przenieś [domenę](../domains.md).

## Czy nadal mogę edytować aplikację w Lovable?

Tak, jeśli przeniesiono tylko aplikację: Lovable nadal synchronizuje się z GitHub, a Figala wdraża każdy push z podłączonego repozytorium.
Jeśli zastąpiono Supabase, kontynuuj pracę z agentem programistycznym. Lovable pisałby nowy kod dla własnego backendu.

## Pytania

### Czy `VITE_SUPABASE_ANON_KEY` to sekret?

Nie, ten klucz z założenia znajduje się w przeglądarce. Dane chroni row-level security w każdej tabeli. Klucz `service_role` jest
sekretem i nigdy nie może znaleźć się w zmiennej `VITE_`.

### Czy to działa także dla Bolt i v0?

Te same kroki działają dla projektu z plikiem `package.json`. Raport migracji platformy Figala szuka klienta Supabase w projektach Lovable
i Bolt, a w innych projektach szuka własnych pakietów Vercel.

### Czy moi użytkownicy muszą zarejestrować się ponownie?

Jeśli zostawisz Supabase Auth, nie. Jeśli go zastąpisz, zaplanuj tę zmianę: hashe haseł można przenieść tylko wtedy, gdy nowa biblioteka akceptuje ten
sam format.
