---
description: Eine Laravel-App mit PostgreSQL auf Servern in der EU bereitstellen: die getestete figala.toml mit FrankenPHP, ein generierter App-Schlüssel, Migrationen vor jedem Release, HTTPS hinter dem Proxy, Queues, Dateien, E-Mail, Limits und was bei einem Fehler zu tun ist.
updated: 2026-12-24
source: frameworks/laravel.md
source_hash: 60089c80d0ca6682
translation: machine
---
# Laravel auf Figala bereitstellen

Figala betreibt Ihre Laravel-App mit FrankenPHP auf Servern in der EU, mit einer verwalteten PostgreSQL-Datenbank, eigenen Domains und
E-Mail. Diese Anleitung wurde am 2026-12-24 mit einer neuen Laravel-13-App unter PHP 8.3 und Node 24 geprüft.

Im kostenlosen Tarif läuft eine App mit eigenem PostgreSQL ohne Karte; die App schläft nach 15 Minuten ohne Anfragen ein und wacht bei
der nächsten wieder auf. Pro kostet 12 € pro Monat und Projekt ohne MwSt.: kein Schlafmodus, eine eigene Domain, Wiederherstellung zu jeder Sekunde der letzten 14 Tage
([Preise](https://figala.dev/pricing.md)).

## Bereitstellen

- **Aus Ihrem Ordner:** `npx figala deploy`. Die CLI packt den Ordner ohne `.env*`, `.git` und installierte Pakete, baut ihn und
  wartet, bis die App live ist. Ohne Konto stellt sie die App trotzdem bereit und gibt einen Link aus, mit dem Sie die App übernehmen.
- **Von GitHub:** Verbinden Sie das Repository (`figala git connect owner/name` oder `connect_git`); jeder Push auf den Branch
  löst ein Deployment aus, und mit dem Tarif Pro erhält jeder Pull Request eine Preview mit eigener Adresse.
- **Mit Ihrem KI-Agenten:** Bitten Sie ihn, die App auf Figala online zu stellen, und geben Sie ihm `https://figala.dev/agents.md`.
- **Aus der Vorlage:** `figala templates deploy laravel --repo my-app`.

Figala baut mit Railpack: Eine `composer.json` zusammen mit einer Datei `artisan` macht das Projekt zu einer Laravel-App. Der Build führt `composer install` aus und, wenn
eine `package.json` vorhanden ist, `npm install` und `npm run build` für Vite. Das Web-Stammverzeichnis ist `public`. Die PHP-Version stammt aus `composer.json`:
`^8.3` ergibt PHP 8.3, `^8.4` ergibt 8.4.

## Konfiguration

Diese `figala.toml` im Stammverzeichnis des Repositorys ist die, die wir ausgeführt haben:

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

Dazu gehören drei kleine Änderungen in der App:

1. **Die PostgreSQL-Erweiterung**, im Abschnitt `require` von `composer.json`: `"ext-pdo_pgsql": "*"`. Railpack installiert die PHP-Erweiterungen, die
   `composer.json` nennt.
2. **Der App-Schlüssel** aus dem generierten Secret, in `config/app.php`. Es wird beim ersten Deployment erstellt und bleibt danach gleich. Wenn Sie
   bereits einen `APP_KEY` haben, setzen Sie ihn stattdessen mit `figala env set APP_KEY=...`, dann hat er Vorrang:

   ```php
   'key' => env('APP_KEY') ?: (env('APP_SECRET') ? 'base64:'.base64_encode(hex2bin(env('APP_SECRET'))) : null),
   ```

3. **HTTPS hinter dem Proxy**, in `bootstrap/app.php`; ohne diese Änderung schreibt Laravel Links mit `http://`:

   ```php
   ->withMiddleware(function (Middleware $middleware): void {
       $middleware->trustProxies(at: '*');
   })
   ```

   Nur der Proxy von Figala und die eigenen Services des Projekts können die App erreichen, daher ist es hier sicher, ihnen zu vertrauen.

Was die Zeilen der `figala.toml` bewirken:

- `predeploy` läuft einmal pro Deployment mit dem neuen Image, bevor der Traffic umgeschaltet wird; wenn eine Migration fehlschlägt, bedient die alte Version
  weiterhin die Anfragen.
- `RAILPACK_SKIP_MIGRATIONS` schaltet die zweite Migration ab, die das Startskript von Railpack sonst bei jedem Start ausführen würde. Das Skript verlinkt weiterhin die
  öffentliche Disk, leert den Cache und speichert die Konfiguration, die Routen und die Views mit den Variablen der laufenden App im Cache.
- `APP_URL` ist die `figala.app`-Adresse der App. Nachdem Sie Ihre eigene Domain verbunden haben, setzen Sie die Variable auf diese Domain: `APP_URL = "https://www.example.com"`.
- `/up` ist die Health-Route, die Laravel selbst mitbringt.

Der Health-Check (`health`) muss mit 2xx antworten, wenn die App bereit ist; bis dahin wird kein Traffic auf die neue Version umgeschaltet.

## Laravel auf Figala

- **Sitzungen, Cache und Queue** verwenden in einer neuen Laravel-App die Datenbank und funktionieren daher ohne weitere Komponenten.
- **Artisan-Befehle:** `figala run -- php artisan tinker` läuft auf Ihrem Rechner mit den Variablen des Service und erreicht die Datenbank über
  einen Tunnel.
- **Der Queue-Worker** (ab dem Tarif Pro) ist ein zweiter Service in derselben `figala.toml`, mit `type = "worker"`, denselben `[env]`-Werten und
  `start = "php artisan queue:work --max-time=3600"`.
- **Der Scheduler** ist ein Cron-Service: `type = "cron"`, `schedule = "*/5 * * * *"` und `command = "php artisan schedule:run"`. Zeitpläne gelten in UTC.
- **Hochgeladene Dateien** bleiben nach einem Deployment nicht auf der Festplatte der App erhalten: Verwenden Sie den [Dateispeicher](../storage.md) mit der Laravel-Disk `s3`
  (`league/flysystem-aws-s3-v3`) oder ein Volume.
- **E-Mail:** Schalten Sie [App-E-Mail](../email.md) ein und setzen Sie `MAIL_MAILER = "smtp"` und `MAIL_URL = "${{mail.SMTP_URL}}"`.

## Umgebungsvariablen

- Setzen Sie sie mit `figala env set KEY=value` oder `set_env` (MCP); Referenzen in der Form `${{db.DATABASE_URL}}` verweisen auf die
  Ressourcen des Projekts. Mehr dazu: [Variablen und Secrets](../variables.md).
- Eine neue Variable ist ein Secret (maskiert, wird nie wieder angezeigt), sofern ihr Name kein öffentliches Präfix hat. Variablen mit `VITE_` sind öffentlich und werden
  an den Build übergeben.

## Wie lange es dauert

Unsere Test-App brauchte am 2026-12-24 von `figala deploy` bis zu einer Live-Adresse 7 Minuten 39 Sekunden, als erster Build eines neuen Projekts: PHP mit
seinen Erweiterungen, Node, die Composer- und npm-Pakete und der Vite-Build beginnen alle mit einem leeren Build-Speicher. Dieselbe App,
ohne Änderung erneut bereitgestellt, brauchte 1 Minute.

## Wenn es fehlschlägt

- `figala deploy --json` gibt die Ursache und eine Lösung zurück; ein Agent ruft `explain_failure` auf.
- Die häufigsten Ursachen: `could not find driver` bedeutet, dass `ext-pdo_pgsql` in `composer.json` fehlt; `No application encryption key`
  bedeutet, dass weder `APP_KEY` noch `APP_SECRET` gesetzt ist; eine `composer.lock`, die mit einer neueren PHP-Version als der in `composer.json` erstellt wurde, bricht
  `composer install` ab.
- Logs: `figala logs --since 1h` (die App) und `figala logs --build` (der letzte Build).
- Die Werte, die jede App einhalten muss (Anfragegröße, Build-Speicher, die Sandbox): [Limits](../limits.md).
