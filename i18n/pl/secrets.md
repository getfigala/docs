---
description: Jak Figala przechowuje sekrety. Szyfrowanie zmiennych, kto może odczytać wartość, gdzie jest maskowana, a gdzie nie, buildy, podglądy, agenci, wymiana po wycieku, eksport i usuwanie.
nav: Jak obsługiwane są sekrety
updated: 2026-12-24
source: secrets.md
source_hash: b75d476dd66bb26b
translation: machine
---
# Jak obsługiwane są sekrety

Sekret to wartość, której potrzebuje Twoja aplikacja i której nikt inny nie powinien widzieć: klucz API, hasło, klucz podpisujący. W Figala jest to
[zmienna](variables.md), a każda nowa zmienna jest sekretem, chyba że jej nazwa ma publiczny prefiks. Ta strona opisuje, gdzie
wartość jest przechowywana, kto może ją odczytać i co zrobić, gdy wycieknie.

## Gdzie przechowywana jest wartość

| Miejsce | Sposób |
|---|---|
| Baza danych platformy | Szyfrowanie AES-256-GCM. Każda wartość ma własny klucz danych, a ten klucz jest zaszyfrowany kluczem głównym (szyfrowanie kopertowe). Zaszyfrowana wartość jest powiązana ze swoim wierszem: po skopiowaniu do innego wiersza nie da się jej odszyfrować |
| Kopie zapasowe tej bazy danych | Te same zaszyfrowane wartości. Klucza głównego nie ma ani w bazie danych, ani w jej kopiach zapasowych |
| Klaster | Gdy aplikacja działa, jej zmienne znajdują się w obiekcie Kubernetes Secret we własnej przestrzeni nazw projektu, a klaster przechowuje obiekty Secret w postaci zaszyfrowanej |
| Twoja aplikacja | Zmienne środowiskowe procesu, jawnym tekstem, tak jak oczekuje tego każda aplikacja |
| Wcześniejsze wdrożenia | Każde wdrożenie zachowuje zaszyfrowaną kopię wartości, z którymi działało, dzięki czemu wycofanie uruchamia aplikację w takim stanie, w jakim była |

Klucz główny jest w posiadaniu Figala. Nie ma klucza zarządzanego przez klienta: dane, których Figala ma nie móc odczytać, zaszyfruj
w przeglądarce lub po swojej stronie kluczem, którego nigdy tu nie przechowujesz.
Strona [Kto prowadzi Figala](https://figala.dev/trust) wyjaśnia, co to oznacza.

## Kto może odczytać wartość

| Kto | Co otrzymuje |
|---|---|
| Wyświetlanie listy zmiennych: panel, `figala env`, `get_env`, `GET /v1/services/{id}/variables` | Nazwy. Wartość sekretu to `null` dla wszystkich, także dla właścicieli |
| `figala run`, `figala db connect` | Wartości, na potrzeby jednego lokalnego polecenia lub połączenia. Wymaga to roli właściciela lub administratora albo tokenu z zakresem `admin`, a każde użycie jest zapisywane w dzienniku audytu |
| `figala export` | Wartości, w `variables.json` i `env/`. Eksport mogą uruchomić tylko właściciele i administratorzy, a każde pobranie jest zapisywane w dzienniku audytu |
| Twój agent przez MCP | Nigdy nie otrzymuje wartości. Żadne narzędzie jej nie zwraca, więc nie może ona trafić do rozmowy |
| Twoja aplikacja | Własne zmienne. Inny projekt nie ma do nich dostępu |
| Pracownicy Figala | Wewnętrzny panel administracyjny nie ma widoku wartości |

Zmiany są zapisywane w dzienniku audytu z nazwami zmiennych, bez wartości.

## Gdzie wartości są maskowane, a gdzie nie

Znane wartości sekretów są zastępowane przez `[redacted]` w:

- logu builda,
- logu migracji i zadania jednorazowego (`figala job`),
- fragmencie, który trafia do wyjaśnienia nieudanego wdrożenia przez AI. Usuwane są z niego także typowe formaty kluczy, hasła w adresach URL i
  adresy e-mail, nawet jeśli nigdy nie zostały ustawione jako zmienna.

**Log działającej aplikacji nie jest maskowany.** To, co aplikacja wypisuje podczas działania, jest zapisywane bez zmian. Nie wypisuj tokenów, całych
nagłówków żądań ani środowiska.

Wartości krótsze niż 4 znaki nie są nigdzie maskowane: ich maskowanie uczyniłoby log nieczytelnym.

## Sekrety w buildzie

- Build otrzymuje tylko zmienne oznaczone jako dostępne w czasie builda (`--build`) oraz te z publicznym prefiksem.
- Wartość trafia do builda jako zamontowany plik sekretu, więc nie jest zapisywana w warstwie obrazu. Twój własny krok builda
  nadal może skopiować ją do pliku: nie rób tego.
- `NEXT_PUBLIC_`, `VITE_` i pozostałe [publiczne prefiksy](variables.md#public-prefixes-and-build-time) są przeznaczone dla wartości, które
  otrzymuje przeglądarka. Wszystko, co ma taką nazwę, jest publiczne.

## Podglądy

Podgląd otrzymuje zmienne organizacji, projektu i własnego środowiska, nigdy zmienne środowiska produkcyjnego. Podgląd
pull requesta z forka nie otrzymuje żadnych sekretów organizacji ani projektu i nie jest budowany, dopóki nie zatwierdzi go właściciel lub
administrator ([Podglądy](previews.md)).

## Bezpieczne ustawianie sekretu

```bash
figala env set STRIPE_KEY --stdin < key.txt      # not visible in the process list
printf %s "$TOKEN" | figala env set API_TOKEN --stdin
```

Jeśli wartości nikt nie musi znać, pozwól, aby utworzyła ją Figala. W `figala.toml`:

```toml
[services.web.env]
SESSION_SECRET = { generate = "secret" }
```

Nie commituj sekretów: `figala deploy` pomija pliki `.env` podczas przesyłania.

## Gdy sekret wycieknie

1. **Utwórz nowy klucz** w usłudze, która go wystawiła.
2. **Ustaw go:** `figala env set STRIPE_KEY --stdin < new-key.txt`
3. **Wdróż ponownie:** `figala redeploy`. Do tego czasu działające instancje zachowują starą wartość.
4. **Unieważnij stary klucz** w usłudze, która go wystawiła. Ten krok kończy nadużycie. Wycofanie do starszego wdrożenia przywraca
   wartość, z którą to wdrożenie działało, więc stary klucz nie może już działać.
5. **Sprawdź w dzienniku audytu** w panelu wpisy `variables.reveal` i `variables.update`.

Co można wymienić w Figala:

| Dane uwierzytelniające | Sposób |
|---|---|
| Token API (`fgl_…`) | Unieważnij go w panelu i utwórz nowy. Tokeny wygasają najpóźniej po 365 dniach, a przechowywany jest tylko ich hash |
| Dane uwierzytelniające SMTP | `figala mail smtp revoke <id>`, a następnie `figala mail smtp create` |
| Klucze bucketu | `POST /v1/buckets/{id}/keys` lub strona bucketu w panelu |
| Wygenerowany sekret | `figala env set SESSION_SECRET --stdin` z nową wartością |
| Hasło bazy danych | Jeszcze niedostępne. Dostęp z internetu jest domyślnie wyłączony, a `figala db public off` zamyka go natychmiast; wewnątrz klastra żaden inny projekt nie ma dostępu do bazy danych |

## Eksport i usuwanie

Eksport zawiera wszystkie sekrety, ponieważ projekt należy do Ciebie; jego części są zaszyfrowane w spoczynku i pobierane przez linki,
które działają przez jedną godzinę ([Eksport i zmiana dostawcy](export.md)).

Gdy projekt zostanie usunięty, jego zmienne są przechowywane w postaci zaszyfrowanej przez 7 dni, aby można go było przywrócić, a następnie są trwale
usuwane.

## Zgłaszanie problemu

Jeśli sekret pojawi się tam, gdzie według tej strony nie może się pojawić, daj nam znać: [Bezpieczeństwo](security.md).
