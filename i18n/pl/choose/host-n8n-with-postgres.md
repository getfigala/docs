---
description: Uruchom własne n8n z PostgreSQL, HTTPS, webhookami, e-mailem i kopiami zapasowymi: czego potrzebuje, ile kosztuje na kilku platformach i jaka konfiguracja wdraża je na Figala.
nav: Hosting n8n z Postgres
updated: 2026-12-23
source: choose/host-n8n-with-postgres.md
source_hash: dffa22eee88a5869
translation: machine
---
# Hosting n8n z PostgreSQL

**Krótka odpowiedź.** Samodzielnie hostowane n8n potrzebuje jednego kontenera, który nigdy nie zasypia, około 1 GB pamięci, bazy danych PostgreSQL, publicznego
adresu HTTPS dla webhooków i stałego klucza szyfrowania. Na Figala szablon n8n konfiguruje to wszystko w około dwie minuty w planie
Pro, za 12 € miesięcznie, a Postgres można cofnąć do dowolnej sekundy z ostatnich 14 dni. Własny serwer albo platforma, która uruchamia dowolny
kontener, kosztuje mniej, jeśli samodzielnie dbasz o kopie zapasowe. n8n Cloud to właściwy wybór, jeśli nie chcesz samodzielnie aktualizować n8n.

Tę stronę napisała Figala. Fakty o n8n pochodzą z jego dokumentacji, a ceny ze stron samych dostawców,
odczytanych 23 grudnia 2026 i wymienionych w sekcji [Źródła](sources.md#host-n8n-with-postgres).

## Dlaczego PostgreSQL

n8n domyślnie używa SQLite: jednego pliku obok programu. Obsługuje także PostgreSQL 16, 17 i 18. Z PostgreSQL

- przepływy pracy, dane uwierzytelniające i historia uruchomień są w bazie danych z prawdziwymi kopiami zapasowymi,
- kontener można wymienić lub zaktualizować bez ich utraty,
- możesz później przejść na tryb kolejki z kilkoma workerami.

## Czego potrzebuje n8n

| Wymaganie | Dlaczego |
|---|---|
| Kontener, który jest zawsze włączony | przepływ pracy z harmonogramem lub webhookiem nie uruchomi się w uśpionej aplikacji |
| Około 1 GB pamięci | edytor i uruchomienia korzystają z jednego procesu |
| PostgreSQL | patrz wyżej |
| Stały `N8N_ENCRYPTION_KEY` | n8n szyfruje nim zapisane dane uwierzytelniające; z nowym kluczem nie da się ich odczytać |
| Publiczny adres w `N8N_WEBHOOK_URL` | w przeciwnym razie n8n pokazuje adresy webhooków, do których nikt nie może dotrzeć |
| SMTP | zaproszenia i resetowanie haseł |
| Mały wolumin dla `/home/node/.n8n` | ustawienia i pliki zapisywane przez przepływy pracy |

## Ile to kosztuje

Miesięcznie, bez VAT, za jedno n8n i jego PostgreSQL:

| Gdzie | Cena | Kto aktualizuje i robi kopie zapasowe |
|---|---|---|
| **Figala** Pro | 12 € | Figala prowadzi Postgres i jego kopie zapasowe; ty zmieniasz wersję n8n |
| **Hostim.dev** | około 3.50 € | codzienne kopie zapasowe bazy danych, 7 dni; ty zmieniasz wersję n8n |
| **Sliplane** serwer Starter | 9 € | twój własny kontener Postgres na tym samym serwerze, bez zarządzanych kopii zapasowych; z zarządzanym Postgres 28 € |
| **Pethost** Starter | 9.99 € | nocne migawki; na maszynie jest miejsce na więcej aplikacji |
| **n8n Cloud** Starter | 20 €, przy rozliczeniu rocznym | n8n robi wszystko; 2,500 uruchomień miesięcznie |

Samodzielnie hostowane n8n nie ma limitu liczby uruchomień. Na Figala zużywa całą pamięć planu Pro, więc zaplanuj je jako osobny projekt.

## Wdróż na Figala

Szablon znajduje się na [figala.dev/templates](https://figala.dev/templates). Za pomocą CLI:

```bash
npm i -g figala
figala login
figala templates deploy n8n
```

Albo powiedz swojemu agentowi:

<!-- prompt -->

> Wdróż szablon n8n na Figala z bazą danych Postgres i podaj mi adres.

<!-- /prompt -->

Szablon wymaga płatnego planu, ponieważ nigdy nie zasypia i ma wolumin; polecenie poda ci link do płatności. Oto co
zawiera szablon, jeśli wolisz trzymać go we własnym repozytorium:

```toml
[services.n8n]
type = "image"
image = "docker.io/n8nio/n8n:2.48.5"
primary = true
port = 5678
health = "/healthz/readiness"
size = "1gb"
volume = { path = "/home/node/.n8n", size = "1gb" }

[services.n8n.env]
DB_TYPE = "postgresdb"
DB_POSTGRESDB_HOST = "${{db.PGHOST}}"
DB_POSTGRESDB_PORT = "${{db.PGPORT}}"
DB_POSTGRESDB_DATABASE = "${{db.PGDATABASE}}"
DB_POSTGRESDB_USER = "${{db.PGUSER}}"
DB_POSTGRESDB_PASSWORD = "${{db.PGPASSWORD}}"
N8N_ENCRYPTION_KEY = { generate = "secret" }
N8N_USER_MANAGEMENT_JWT_SECRET = { generate = "secret" }
N8N_EDITOR_BASE_URL = "${{n8n.PUBLIC_URL}}/"
N8N_WEBHOOK_URL = "${{n8n.PUBLIC_URL}}/"
N8N_PROXY_HOPS = "1"
N8N_EMAIL_MODE = "smtp"
N8N_SMTP_HOST = "${{mail.SMTP_HOST}}"
N8N_SMTP_PORT = "${{mail.SMTP_PORT}}"
N8N_SMTP_USER = "${{mail.SMTP_USER}}"
N8N_SMTP_PASS = "${{mail.SMTP_PASSWORD}}"
N8N_SMTP_SENDER = "${{mail.SMTP_FROM}}"
N8N_SMTP_SSL = "true"
N8N_SMTP_STARTTLS = "false"

[databases.db]
engine = "postgres"

[mail]
smtp = true
```

Klucz szyfrowania jest generowany raz i pozostaje taki sam przy każdym wdrożeniu. Podczas naszego pomiaru szablonu n8n odpowiedziało pod
adresem kontroli stanu 130 sekund po starcie, z utworzonymi tabelami.

**Pierwszy odwiedzający zostaje właścicielem n8n.** Dlatego adres pozostaje zamknięty dla wszystkich poza tobą, dopóki nie utworzysz
konta właściciela i nie otworzysz adresu.

## Przenieś istniejące n8n

1. Ustaw stary klucz szyfrowania w nowym n8n: `figala env set N8N_ENCRYPTION_KEY`, z wartością ze starego pliku `.env` lub z
   pliku `config` w jego folderze `.n8n`. Bez niego nie da się odczytać zapisanych danych uwierzytelniających.
2. Jeśli stare n8n używa PostgreSQL, skopiuj bazę danych zgodnie z opisem na stronie [Migracja z innej platformy](../migrate.md);
   przepływy pracy, użytkownicy i dane uwierzytelniające przeniosą się razem z nią.
3. Jeśli używa SQLite, pobierz przepływy pracy w starym edytorze, zaimportuj je w nowym i ponownie wprowadź dane uwierzytelniające.
4. Otwórz każdy przepływ pracy, który zaczyna się od webhooka, i zmień adres w usłudze, która go wywołuje.

Jeśli masz plik Compose, [konwerter](../docker-compose.md) utworzy na jego podstawie konfigurację.

## Kiedy Figala nie jest właściwym miejscem

- **Potrzebujesz trybu kolejki z kilkoma workerami.** To główne n8n, workery i Valkey, czyli więcej niż pamięć planu Pro: licz się z planem
  Business, 49 €.
- **Oferujesz n8n swoim klientom.** Licencja n8n zezwala na własny użytek wewnętrzny, na dowolnym hoście.
- **Twoje przepływy pracy codziennie zużywają godziny czasu procesora.** Własny serwer jest tańszy.

## Pytania

### Czy n8n może działać w darmowym planie?

Nie w użyteczny sposób. W darmowym planie Figala aplikacja zasypia po 15 minutach bez odwiedzających, a harmonogram wewnątrz n8n jej nie
wybudza.

### Jak zaktualizować n8n?

Zmień wersję w `image` i wdróż. n8n zatrzymuje się na chwilę, ponieważ dwie kopie nie mogą używać tego samego woluminu. Przed dużym
przeskokiem wersji przeczytaj informacje n8n o zmianach niezgodnych wstecz; jeśli coś pójdzie nie tak, przywróć bazę danych do minuty sprzed aktualizacji i
wróć do poprzedniej wersji.

### Czy n8n może połączyć się z moją bazą danych u innego dostawcy?

Tak, połączenia wychodzące są otwarte, z wyjątkiem portów SMTP 25, 465 i 587.
