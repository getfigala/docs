---
description: Wdróż aplikację Laravel z PostgreSQL na serwerach w UE: sprawdzony plik figala.toml z FrankenPHP, wygenerowany klucz aplikacji, migracje przed każdym wydaniem, HTTPS za proxy, kolejki, pliki, e-mail, limity i co zrobić, gdy coś się nie powiedzie.
updated: 2026-12-24
source: frameworks/laravel.md
source_hash: 60089c80d0ca6682
translation: machine
---
# Wdrażanie Laravel na Figala

Figala uruchamia Twoją aplikację Laravel z FrankenPHP na serwerach w UE, z zarządzaną bazą danych PostgreSQL, własnymi domenami i
e-mailem. Ten przewodnik sprawdzono z nową aplikacją Laravel 13 na PHP 8.3 i Node 24 w dniu 2026-12-24.

Plan darmowy obejmuje jedną aplikację z własnym PostgreSQL, bez karty; aplikacja usypia po 15 minutach bez żądań i wybudza się przy
następnym. Pro kosztuje €12 miesięcznie za projekt bez VAT: bez usypiania, z własną domeną i przywracaniem do dowolnej sekundy z ostatnich 14 dni
([cennik](https://figala.dev/pricing.md)).

## Wdrożenie

- **Z Twojego folderu:** `npx figala deploy`. CLI pakuje folder bez `.env*`, `.git` i zainstalowanych pakietów, buduje go i
  czeka, aż aplikacja zacznie działać na żywo. Bez konta też ją wdraża i wyświetla link do przejęcia aplikacji.
- **Z GitHub:** podłącz repozytorium (`figala git connect owner/name` lub `connect_git`); każdy push do gałęzi
  uruchamia wdrożenie, a w planie Pro każdy pull request dostaje podgląd z własnym adresem.
- **Z Twoim agentem AI:** poproś go o umieszczenie aplikacji online na Figala i podaj mu `https://figala.dev/agents.md`.
- **Z szablonu:** `figala templates deploy laravel --repo my-app`.

Figala buduje za pomocą Railpack: `composer.json` razem z plikiem `artisan` oznacza aplikację Laravel. Build uruchamia `composer install`, a jeśli
istnieje `package.json`, także `npm install` i `npm run build` dla Vite. Katalogiem głównym serwera WWW jest `public`. Wersja PHP pochodzi z `composer.json`:
`^8.3` daje PHP 8.3, `^8.4` daje 8.4.

## Konfiguracja

Ten plik `figala.toml` w katalogu głównym repozytorium to dokładnie ten, który uruchomiliśmy:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
# A new database may still restart in its first minutes: the migration retries twice.
predeploy = "php artisan migrate --force || { sleep 20; php artisan migrate --force; } || { sleep 40; php artisan migrate --force; }"
health = "/up"

[services.web.env]
APP_ENV = "production"
APP_DEBUG = "false"
APP_SECRET = { generate = "secret" }
APP_URL = "${{web.PUBLIC_URL}}"
LOG_CHANNEL = "stderr"
DB_CONNECTION = "pgsql"
DB_URL = "${{db.DATABASE_URL}}"
RAILPACK_SKIP_MIGRATIONS = "true"

[databases.db]
engine = "postgres"
```

Do tego potrzebne są trzy małe zmiany w aplikacji:

1. **Rozszerzenie PostgreSQL**, w części `require` pliku `composer.json`: `"ext-pdo_pgsql": "*"`. Railpack instaluje rozszerzenia PHP, które
   wymienia `composer.json`.
2. **Klucz aplikacji** z wygenerowanego sekretu, w `config/app.php`. Powstaje przy pierwszym wdrożeniu i później się nie zmienia. Jeśli
   masz już `APP_KEY`, ustaw go zamiast tego poleceniem `figala env set APP_KEY=...`, a będzie miał pierwszeństwo:

   ```php
   'key' => env('APP_KEY') ?: (env('APP_SECRET') ? 'base64:'.base64_encode(hex2bin(env('APP_SECRET'))) : null),
   ```

3. **HTTPS za proxy**, w `bootstrap/app.php`; bez tego Laravel generuje linki `http://`:

   ```php
   ->withMiddleware(function (Middleware $middleware): void {
       $middleware->trustProxies(at: '*');
   })
   ```

   Do aplikacji mogą dotrzeć tylko proxy Figala i własne usługi projektu, więc zaufanie im jest tutaj bezpieczne.

Co robią poszczególne wiersze `figala.toml`:

- `predeploy` uruchamia się raz na wdrożenie, z nowym obrazem, przed przełączeniem ruchu; jeśli migracja się nie powiedzie, stara wersja nadal
  obsługuje ruch.
- `RAILPACK_SKIP_MIGRATIONS` wyłącza drugą migrację, którą skrypt startowy Railpack uruchamiałby przy każdym starcie. Skrypt nadal tworzy dowiązanie do
  dysku publicznego, czyści pamięć podręczną i zapisuje w niej konfigurację, trasy i widoki ze zmiennymi działającej aplikacji.
- `APP_URL` to adres aplikacji w `figala.app`. Po podłączeniu własnej domeny ustaw tę zmienną na jej adres: `APP_URL = "https://www.example.com"`.
- `/up` to własna trasa Laravel do kontroli stanu.

Kontrola stanu (`health`) musi zwrócić odpowiedź 2xx, gdy aplikacja jest gotowa; do tego czasu ruch nie jest przełączany na nową wersję.

## Laravel na Figala

- **Sesje, pamięć podręczna i kolejka** w nowej aplikacji Laravel korzystają z bazy danych, więc działają bez niczego dodatkowego.
- **Polecenia Artisan:** `figala run -- php artisan tinker` działa na Twoim komputerze ze zmiennymi usługi i łączy się z bazą danych przez
  tunel.
- **Worker kolejki** (od planu Pro) to druga usługa w tym samym `figala.toml`, z `type = "worker"`, tymi samymi wartościami `[env]` i
  `start = "php artisan queue:work --max-time=3600"`.
- **Harmonogram** to usługa cron: `type = "cron"`, `schedule = "*/5 * * * *"` i `command = "php artisan schedule:run"`. Harmonogramy są podawane w UTC.
- **Przesłane pliki** nie pozostają na dysku aplikacji po wdrożeniu: użyj [magazynu plików](../storage.md) z dyskiem `s3` w Laravel
  (`league/flysystem-aws-s3-v3`) albo woluminu.
- **E-mail:** włącz [e-mail aplikacji](../email.md) i ustaw `MAIL_MAILER = "smtp"` oraz `MAIL_URL = "${{mail.SMTP_URL}}"`.

## Zmienne środowiskowe

- Ustawiaj je za pomocą `figala env set KEY=value` lub `set_env` (MCP); odwołania w stylu `${{db.DATABASE_URL}}` wskazują na
  zasoby projektu. Więcej: [Zmienne i sekrety](../variables.md).
- Nowa zmienna jest sekretem (zamaskowanym, nigdy więcej niepokazywanym), chyba że jej nazwa ma publiczny prefiks. Zmienne `VITE_` są publiczne i są przekazywane
  do buildu.

## Ile to trwa

Nasza aplikacja testowa przeszła od `figala deploy` do działającego adresu w 7 minut 39 sekund w dniu 2026-12-24, jako pierwszy build nowego projektu: PHP z
rozszerzeniami, Node, pakiety Composer i npm oraz build Vite zaczynają wtedy od pustego magazynu buildów. Ta sama aplikacja,
wdrożona ponownie bez zmian, potrzebowała 1 minuty.

## Gdy coś się nie powiedzie

- `figala deploy --json` zwraca przyczynę i sposób naprawy; agent wywołuje `explain_failure`.
- Najczęstsze przyczyny: `could not find driver` oznacza, że w `composer.json` brakuje `ext-pdo_pgsql`; `No application encryption key`
  oznacza, że nie ustawiono ani `APP_KEY`, ani `APP_SECRET`; `composer.lock` utworzony w nowszej wersji PHP niż ta w `composer.json` zatrzymuje
  `composer install`.
- Logi: `figala logs --since 1h` (aplikacja) i `figala logs --build` (ostatni build).
- Wartości, w których musi się zmieścić każda aplikacja (rozmiar żądania, pamięć buildu, sandbox): [Limity](../limits.md).
