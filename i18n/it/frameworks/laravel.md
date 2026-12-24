---
description: Distribuire un'app Laravel con PostgreSQL su server nell'UE: il figala.toml testato con FrankenPHP, una chiave dell'app generata, le migrazioni prima di ogni rilascio, HTTPS dietro il proxy, code, file, e-mail, limiti e cosa fare quando fallisce.
updated: 2026-12-24
source: frameworks/laravel.md
source_hash: 60089c80d0ca6682
translation: machine
---
# Distribuire Laravel su Figala

Figala esegue la tua app Laravel con FrankenPHP su server nell'UE, con un database PostgreSQL gestito, domini personalizzati ed
e-mail. Questa guida è stata verificata con una nuova app Laravel 13 su PHP 8.3 e Node 24 il 2026-12-24.

Il piano gratuito esegue un'app con il proprio PostgreSQL senza carta; l'app va in sospensione dopo 15 minuti senza richieste e si riattiva
alla richiesta successiva. Pro costa 12 € al mese per progetto, IVA esclusa: nessuna sospensione, un dominio personalizzato, ripristino a qualsiasi secondo degli ultimi 14 giorni
([prezzi](https://figala.dev/pricing.md)).

## Distribuire

- **Dalla tua cartella:** `npx figala deploy`. La CLI impacchetta la cartella senza `.env*`, `.git` e i pacchetti installati, ne esegue la build e
  attende che l'app sia online. Senza un account la distribuisce comunque e mostra un link per rivendicare l'app.
- **Da GitHub:** collega il repository (`figala git connect owner/name`, oppure `connect_git`); ogni push sul branch
  avvia un deployment e, con il piano Pro, ogni pull request riceve un'anteprima con un proprio indirizzo.
- **Con il tuo agente AI:** chiedigli di mettere online l'app su Figala e dagli `https://figala.dev/agents.md`.
- **Dal template:** `figala templates deploy laravel --repo my-app`.

Figala esegue la build con Railpack: un `composer.json` con un file `artisan` la identifica come app Laravel. La build esegue `composer install` e, quando
c'è un `package.json`, `npm install` e `npm run build` per Vite. La radice web è `public`. La versione di PHP viene da `composer.json`:
`^8.3` dà PHP 8.3, `^8.4` dà 8.4.

## Configurazione

Questo `figala.toml` nella radice del repository è quello che abbiamo eseguito:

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

Lo accompagnano tre piccole modifiche nell'app:

1. **L'estensione PostgreSQL**, nella parte `require` di `composer.json`: `"ext-pdo_pgsql": "*"`. Railpack installa le estensioni PHP
   indicate in `composer.json`.
2. **La chiave dell'app** dal segreto generato, in `config/app.php`. Viene creata al primo deployment e in seguito resta la stessa. Se
   hai già una `APP_KEY`, impostala invece con `figala env set APP_KEY=...`: avrà la precedenza:

   ```php
   'key' => env('APP_KEY') ?: (env('APP_SECRET') ? 'base64:'.base64_encode(hex2bin(env('APP_SECRET'))) : null),
   ```

3. **HTTPS dietro il proxy**, in `bootstrap/app.php`; senza questa modifica Laravel scrive link `http://`:

   ```php
   ->withMiddleware(function (Middleware $middleware): void {
       $middleware->trustProxies(at: '*');
   })
   ```

   Solo il proxy di Figala e i servizi del progetto stesso possono raggiungere l'app, quindi qui è sicuro considerarli attendibili.

Cosa fanno le righe di `figala.toml`:

- `predeploy` viene eseguito una volta per deployment con la nuova immagine, prima che il traffico venga spostato; se una migrazione fallisce, la versione precedente continua
  a servire le richieste.
- `RAILPACK_SKIP_MIGRATIONS` disattiva la seconda migrazione che lo script di avvio di Railpack eseguirebbe a ogni avvio. Lo script continua a collegare il
  disco pubblico, svuota la cache e mette in cache la configurazione, le route e le viste con le variabili dell'app in esecuzione.
- `APP_URL` è l'indirizzo `figala.app` dell'app. Dopo aver collegato il tuo dominio, impostala su quello: `APP_URL = "https://www.example.com"`.
- `/up` è la route di Laravel per il controllo di salute.

Il controllo di salute (`health`) deve rispondere 2xx quando l'app è pronta; fino ad allora il traffico non viene spostato sulla nuova versione.

## Laravel su Figala

- **Sessioni, cache e coda** usano il database in una nuova app Laravel, quindi funzionano senza bisogno di altro.
- **Comandi Artisan:** `figala run -- php artisan tinker` viene eseguito sul tuo computer con le variabili del servizio e raggiunge il database attraverso
  un tunnel.
- **Il worker della coda** (dal piano Pro) è un secondo servizio nello stesso `figala.toml`, con `type = "worker"`, gli stessi valori `[env]` e
  `start = "php artisan queue:work --max-time=3600"`.
- **Lo scheduler** è un servizio cron: `type = "cron"`, `schedule = "*/5 * * * *"` e `command = "php artisan schedule:run"`. Le pianificazioni sono in UTC.
- **I file caricati** non restano sul disco dell'app dopo un deployment: usa l'[archiviazione file](../storage.md) con il disco `s3` di Laravel
  (`league/flysystem-aws-s3-v3`), oppure un volume.
- **E-mail:** attiva l'[e-mail dell'app](../email.md) e imposta `MAIL_MAILER = "smtp"` e `MAIL_URL = "${{mail.SMTP_URL}}"`.

## Variabili d'ambiente

- Impostale con `figala env set KEY=value` o `set_env` (MCP); i riferimenti nello stile di `${{db.DATABASE_URL}}` puntano alle
  risorse del progetto. Maggiori informazioni: [Variabili e segreti](../variables.md).
- Una nuova variabile è un segreto (mascherato, mai più mostrato) a meno che il suo nome non abbia un prefisso pubblico. Le variabili `VITE_` sono pubbliche e vengono passate
  alla build.

## Quanto tempo richiede

La nostra app di prova è passata da `figala deploy` a un indirizzo online in 7 minuti e 39 secondi il 2026-12-24, come prima build di un nuovo progetto: PHP con
le sue estensioni, Node, i pacchetti Composer e npm e la build di Vite partono tutti da un archivio di build vuoto. La stessa app,
distribuita di nuovo senza modifiche, ha richiesto 1 minuto.

## Quando fallisce

- `figala deploy --json` restituisce la causa e una correzione; un agente chiama `explain_failure`.
- Le cause più comuni: `could not find driver` significa che `ext-pdo_pgsql` manca in `composer.json`; `No application encryption key`
  significa che non è impostata né `APP_KEY` né `APP_SECRET`; un `composer.lock` creato con una versione di PHP più recente di quella in `composer.json` blocca
  `composer install`.
- Log: `figala logs --since 1h` (l'app) e `figala logs --build` (l'ultima build).
- I numeri che ogni app deve rispettare (dimensione delle richieste, memoria di build, la sandbox): [Limiti](../limits.md).
