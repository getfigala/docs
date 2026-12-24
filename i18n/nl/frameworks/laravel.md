---
description: Deploy een Laravel-app met PostgreSQL op servers in de EU: de geteste figala.toml met FrankenPHP, een gegenereerde app-sleutel, migraties vóór elke release, HTTPS achter de proxy, queues, bestanden, e-mail, limieten en wat je doet als het misgaat.
updated: 2026-12-24
source: frameworks/laravel.md
source_hash: 60089c80d0ca6682
translation: machine
---
# Laravel deployen op Figala

Figala draait je Laravel-app met FrankenPHP op servers in de EU, met een beheerde PostgreSQL-database, eigen domeinen en
e-mail. Deze handleiding is op 2026-12-24 gecontroleerd met een nieuwe Laravel 13-app op PHP 8.3 en Node 24.

Het gratis abonnement draait één app met een eigen PostgreSQL, zonder kaart; de app gaat na 15 minuten zonder requests in slaapstand en wordt wakker bij
de volgende. Pro kost €12 per maand per project, exclusief btw: geen slaapstand, een eigen domein, herstel naar elke seconde van de laatste 14 dagen
([prijzen](https://figala.dev/pricing.md)).

## Deployen

- **Vanuit je map:** `npx figala deploy`. De CLI pakt de map in zonder `.env*`, `.git` en geïnstalleerde packages, bouwt de app en
  wacht tot die live is. Zonder account deployt de CLI ook en toont dan een link om de app te claimen.
- **Vanuit GitHub:** koppel de repository (`figala git connect owner/name`, of `connect_git`); elke push naar de branch
  wordt gedeployd, en met het Pro-abonnement krijgt elke pull request een preview met een eigen adres.
- **Met je AI-agent:** vraag de agent om de app op Figala online te zetten en geef `https://figala.dev/agents.md` mee.
- **Vanuit de template:** `figala templates deploy laravel --repo my-app`.

Figala bouwt met Railpack: een `composer.json` samen met een `artisan`-bestand maakt er een Laravel-app van. De build voert `composer install` uit en, als
er een `package.json` is, `npm install` en `npm run build` voor Vite. De webroot is `public`. De PHP-versie komt uit `composer.json`:
`^8.3` geeft PHP 8.3, `^8.4` geeft 8.4.

## Configuratie

Deze `figala.toml` in de root van de repository is de versie die we hebben gedraaid:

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

Daar horen drie kleine wijzigingen in de app bij:

1. **De PostgreSQL-extensie**, in het `require`-gedeelte van `composer.json`: `"ext-pdo_pgsql": "*"`. Railpack installeert de PHP-extensies die
   `composer.json` noemt.
2. **De app-sleutel** uit de gegenereerde secret, in `config/app.php`. Die wordt bij de eerste deployment aangemaakt en blijft daarna hetzelfde. Als je
   al een `APP_KEY` hebt, stel die dan in met `figala env set APP_KEY=...`; die krijgt voorrang:

   ```php
   'key' => env('APP_KEY') ?: (env('APP_SECRET') ? 'base64:'.base64_encode(hex2bin(env('APP_SECRET'))) : null),
   ```

3. **HTTPS achter de proxy**, in `bootstrap/app.php`; zonder deze wijziging schrijft Laravel `http://`-links:

   ```php
   ->withMiddleware(function (Middleware $middleware): void {
       $middleware->trustProxies(at: '*');
   })
   ```

   Alleen de proxy van Figala en de eigen services van het project kunnen de app bereiken, dus je kunt ze hier veilig vertrouwen.

Wat de regels van `figala.toml` doen:

- `predeploy` draait één keer per deployment met de nieuwe image, voordat het verkeer overschakelt; als een migratie mislukt, blijft de oude versie
  het verkeer afhandelen.
- `RAILPACK_SKIP_MIGRATIONS` schakelt de tweede migratie uit die het startscript van Railpack anders bij elke start zou uitvoeren. Het script linkt nog steeds de
  publieke disk, leegt de cache en cachet de configuratie, routes en views met de variabelen van de draaiende app.
- `APP_URL` is het `figala.app`-adres van de app. Nadat je je eigen domein hebt gekoppeld, stel je het daarop in: `APP_URL = "https://www.example.com"`.
- `/up` is de eigen health-route van Laravel.

De health check (`health`) moet met 2xx antwoorden wanneer de app klaar is; tot dat moment wordt er geen verkeer naar de nieuwe versie overgeschakeld.

## Laravel op Figala

- **Sessies, cache en queue** gebruiken in een nieuwe Laravel-app de database, dus ze werken zonder iets extra's.
- **Artisan-commando's:** `figala run -- php artisan tinker` draait op je eigen machine met de variabelen van de service en bereikt de database via
  een tunnel.
- **De queue-worker** (vanaf het Pro-abonnement) is een tweede service in dezelfde `figala.toml`, met `type = "worker"`, dezelfde `[env]`-waarden en
  `start = "php artisan queue:work --max-time=3600"`.
- **De scheduler** is een cron-service: `type = "cron"`, `schedule = "*/5 * * * *"` en `command = "php artisan schedule:run"`. Schema's zijn in UTC.
- **Geüploade bestanden** blijven na een deployment niet op de schijf van de app staan: gebruik [bestandsopslag](../storage.md) met de `s3`-disk van Laravel
  (`league/flysystem-aws-s3-v3`), of een volume.
- **E-mail:** schakel [app-e-mail](../email.md) in en stel `MAIL_MAILER = "smtp"` en `MAIL_URL = "${{mail.SMTP_URL}}"` in.

## Omgevingsvariabelen

- Stel ze in met `figala env set KEY=value` of `set_env` (MCP); verwijzingen zoals `${{db.DATABASE_URL}}` wijzen naar de
  resources van het project. Meer: [Variabelen en secrets](../variables.md).
- Een nieuwe variabele is een secret (gemaskeerd, wordt nooit meer getoond), tenzij de naam een publiek prefix heeft. `VITE_`-variabelen zijn publiek en worden
  aan de build meegegeven.

## Hoelang het duurt

Onze testapp ging op 2026-12-24 in 7 minuten en 39 seconden van `figala deploy` naar een live adres, als eerste build van een nieuw project: PHP met
de extensies, Node, de Composer- en npm-packages en de Vite-build beginnen allemaal met een lege buildopslag. Dezelfde app,
opnieuw gedeployd zonder wijziging, had 1 minuut nodig.

## Als het misgaat

- `figala deploy --json` geeft de oorzaak en een oplossing terug; een agent roept `explain_failure` aan.
- De meest voorkomende oorzaken: `could not find driver` betekent dat `ext-pdo_pgsql` ontbreekt in `composer.json`; `No application encryption key`
  betekent dat noch `APP_KEY` noch `APP_SECRET` is ingesteld; een `composer.lock` die is gemaakt met een nieuwere PHP-versie dan die in `composer.json` laat
  `composer install` stoppen.
- Logs: `figala logs --since 1h` (de app) en `figala logs --build` (de laatste build).
- De getallen waar elke app binnen moet blijven (requestgrootte, buildgeheugen, de sandbox): [Limieten](../limits.md).
