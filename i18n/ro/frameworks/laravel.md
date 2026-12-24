---
description: Implementați (deploy) o aplicație Laravel cu PostgreSQL pe servere din UE: fișierul figala.toml testat cu FrankenPHP, o cheie de aplicație generată, migrări înaintea fiecărei lansări, HTTPS în spatele proxy-ului, cozi, fișiere, e-mail, limite și ce este de făcut în caz de eșec.
updated: 2026-12-24
source: frameworks/laravel.md
source_hash: 60089c80d0ca6682
translation: machine
---
# Implementați (deploy) Laravel pe Figala

Figala rulează aplicația dumneavoastră Laravel cu FrankenPHP pe servere din UE, cu o bază de date PostgreSQL administrată, domenii proprii și
e-mail. Acest ghid a fost verificat cu o aplicație Laravel 13 nouă, pe PHP 8.3 și Node 24, la 2026-12-24.

Planul gratuit rulează o aplicație cu propriul PostgreSQL, fără card; aplicația intră în repaus după 15 minute fără cereri și se reactivează la
următoarea cerere. Pro costă €12 pe lună per proiect, fără TVA: fără repaus, un domeniu propriu, restaurare la orice secundă din ultimele 14 zile
([prețuri](https://figala.dev/pricing.md)).

## Implementare (deploy)

- **Din folderul dumneavoastră:** `npx figala deploy`. CLI împachetează folderul fără `.env*`, `.git` și pachetele instalate, îi face build-ul și
  așteaptă până când aplicația este online. Fără un cont, o implementează oricum și afișează un link pentru a revendica aplicația.
- **Din GitHub:** conectați repository-ul (`figala git connect owner/name` sau `connect_git`); fiecare push pe branch
  declanșează o implementare (deployment), iar cu planul Pro fiecare pull request primește o previzualizare cu propria adresă.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy laravel --repo my-app`.

Figala face build-ul cu Railpack: un `composer.json` împreună cu un fișier `artisan` o identifică drept aplicație Laravel. Build-ul rulează `composer install` și, când
există un `package.json`, `npm install` și `npm run build` pentru Vite. Rădăcina web este `public`. Versiunea PHP provine din `composer.json`:
`^8.3` înseamnă PHP 8.3, `^8.4` înseamnă 8.4.

## Configurare

Acest `figala.toml` din rădăcina repository-ului este cel pe care l-am rulat:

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

Acesta este însoțit de trei mici modificări în aplicație:

1. **Extensia PostgreSQL**, în secțiunea `require` din `composer.json`: `"ext-pdo_pgsql": "*"`. Railpack instalează extensiile PHP pe care
   le menționează `composer.json`.
2. **Cheia aplicației** din secretul generat, în `config/app.php`. Acesta este creat la prima implementare și rămâne același ulterior. Dacă
   aveți deja un `APP_KEY`, setați-l în schimb cu `figala env set APP_KEY=...`, iar acesta are prioritate:

   ```php
   'key' => env('APP_KEY') ?: (env('APP_SECRET') ? 'base64:'.base64_encode(hex2bin(env('APP_SECRET'))) : null),
   ```

3. **HTTPS în spatele proxy-ului**, în `bootstrap/app.php`; fără această modificare, Laravel scrie linkuri `http://`:

   ```php
   ->withMiddleware(function (Middleware $middleware): void {
       $middleware->trustProxies(at: '*');
   })
   ```

   Numai proxy-ul Figala și serviciile proprii ale proiectului pot ajunge la aplicație, așa că este sigur să le acordați încredere aici.

Ce fac liniile din `figala.toml`:

- `predeploy` rulează o dată per implementare, cu imaginea nouă, înainte de comutarea traficului; dacă o migrare eșuează, versiunea veche continuă
  să servească traficul.
- `RAILPACK_SKIP_MIGRATIONS` dezactivează a doua migrare, pe care scriptul de pornire al Railpack ar rula-o la fiecare pornire. Scriptul creează în continuare linkul către
  discul public, golește cache-ul și pune în cache configurația, rutele și view-urile cu variabilele aplicației care rulează.
- `APP_URL` este adresa `figala.app` a aplicației. După ce conectați domeniul propriu, setați-o la acesta: `APP_URL = "https://www.example.com"`.
- `/up` este ruta de stare proprie a Laravel.

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, traficul nu este comutat către versiunea nouă.

## Laravel pe Figala

- **Sesiunile, cache-ul și coada** folosesc baza de date într-o aplicație Laravel nouă, așa că funcționează fără nimic altceva.
- **Comenzi Artisan:** `figala run -- php artisan tinker` rulează pe calculatorul dumneavoastră cu variabilele serviciului și ajunge la baza de date
  printr-un tunel.
- **Workerul pentru coadă** (începând cu planul Pro) este un al doilea serviciu în același `figala.toml`, cu `type = "worker"`, aceleași valori `[env]` și
  `start = "php artisan queue:work --max-time=3600"`.
- **Planificatorul** este un serviciu cron: `type = "cron"`, `schedule = "*/5 * * * *"` și `command = "php artisan schedule:run"`. Programările sunt în UTC.
- **Fișierele încărcate** nu rămân pe discul aplicației după o implementare: folosiți [stocarea de fișiere](../storage.md) cu discul `s3` din Laravel
  (`league/flysystem-aws-s3-v3`) sau un volum.
- **E-mail:** activați [e-mailul aplicației](../email.md) și setați `MAIL_MAILER = "smtp"` și `MAIL_URL = "${{mail.SMTP_URL}}"`.

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică
  resursele proiectului. Mai multe: [Variabile și secrete](../variables.md).
- O variabilă nouă este un secret (mascat, care nu mai este afișat niciodată), cu excepția cazului în care numele ei are un prefix public. Variabilele `VITE_` sunt publice și sunt transmise
  către build.

## Cât durează

Aplicația noastră de test a ajuns de la `figala deploy` la o adresă online în 7 minute și 39 de secunde la 2026-12-24, ca prim build al unui proiect nou: PHP cu
extensiile sale, Node, pachetele Composer și npm și build-ul Vite pornesc toate de la un spațiu de stocare pentru build-uri gol. Aceeași aplicație,
implementată din nou fără nicio modificare, a avut nevoie de 1 minut.

## În caz de eșec

- `figala deploy --json` returnează cauza și o remediere; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: `could not find driver` înseamnă că `ext-pdo_pgsql` lipsește din `composer.json`; `No application encryption key`
  înseamnă că nu este setat nici `APP_KEY`, nici `APP_SECRET`; un `composer.lock` creat cu o versiune PHP mai nouă decât cea din `composer.json` oprește
  `composer install`.
- Jurnale: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
- Valorile în care trebuie să se încadreze fiecare aplicație (dimensiunea cererii, memoria pentru build, sandbox-ul): [Limite](../limits.md).
