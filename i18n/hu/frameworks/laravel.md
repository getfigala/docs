---
description: Laravel app telepítése PostgreSQL adatbázissal, EU-s szervereken: a kipróbált figala.toml FrankenPHP-vel, generált alkalmazáskulcs, migrációk minden kiadás előtt, HTTPS a proxy mögött, várólisták, fájlok, e-mail, korlátok, és mi a teendő, ha valami nem sikerül.
updated: 2026-12-24
source: frameworks/laravel.md
source_hash: 60089c80d0ca6682
translation: machine
---
# Laravel telepítése a Figalára

A Figala FrankenPHP-vel futtatja a Laravel appodat EU-s szervereken, felügyelt PostgreSQL adatbázissal, saját domainekkel és
levelezéssel. Ezt az útmutatót 2026-12-24-én ellenőriztük egy új Laravel 13 appal, PHP 8.3 és Node 24 alatt.

Az ingyenes csomag egy appot futtat saját PostgreSQL adatbázissal, kártya nélkül; az app 15 perc kérés nélküli idő után elalszik, és
a következő kérésre felébred. A Pro projektenként havi 12 €, áfa nélkül: nincs elalvás, jár hozzá saját domain és visszaállítás az utolsó 14 nap bármelyik másodpercére
([árak](https://figala.dev/pricing.md)).

## Telepítés

- **A mappádból:** `npx figala deploy`. A CLI becsomagolja a mappát a `.env*`, a `.git` és a telepített csomagok nélkül, buildeli, és
  megvárja, amíg az app él. Fiók nélkül is telepít, és kiír egy linket, amellyel átveheted az appot.
- **GitHubról:** kösd be a repositoryt (`figala git connect owner/name` vagy `connect_git`); az ágra érkező minden push
  telepítést indít, a Pro csomaggal pedig minden pull request saját című előnézetet kap.
- **Az AI-ügynököddel:** kérd meg, hogy tegye ki az appot a Figalára, és add meg neki ezt a címet: `https://figala.dev/agents.md`.
- **A sablonból:** `figala templates deploy laravel --repo my-app`.

A Figala a Railpackkel buildel: a `composer.json` és egy `artisan` fájl együtt jelzi, hogy Laravel appról van szó. A build lefuttatja a `composer install` parancsot, és ha
van `package.json`, akkor a Vite-hoz az `npm install` és az `npm run build` parancsot is. A webgyökér a `public`. A PHP verziója a `composer.json` fájlból jön:
a `^8.3` PHP 8.3-at ad, a `^8.4` 8.4-et.

## Konfiguráció

Ezt a `figala.toml` fájlt futtattuk, a repository gyökerében:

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

Az appban három kisebb módosítás tartozik hozzá:

1. **A PostgreSQL bővítmény** a `composer.json` `require` részében: `"ext-pdo_pgsql": "*"`. A Railpack azokat a PHP bővítményeket telepíti, amelyeket
   a `composer.json` megnevez.
2. **Az alkalmazáskulcs** a generált titokból, a `config/app.php` fájlban. Az első telepítéskor jön létre, és utána változatlan marad. Ha
   már van `APP_KEY` kulcsod, inkább azt állítsd be a `figala env set APP_KEY=...` paranccsal, és az élvez elsőbbséget:

   ```php
   'key' => env('APP_KEY') ?: (env('APP_SECRET') ? 'base64:'.base64_encode(hex2bin(env('APP_SECRET'))) : null),
   ```

3. **HTTPS a proxy mögött**, a `bootstrap/app.php` fájlban; enélkül a Laravel `http://` linkeket ír:

   ```php
   ->withMiddleware(function (Middleware $middleware): void {
       $middleware->trustProxies(at: '*');
   })
   ```

   Az appot csak a Figala proxyja és a projekt saját szolgáltatásai érik el, ezért itt biztonságos megbízni bennük.

Mit csinálnak a `figala.toml` sorai:

- A `predeploy` telepítésenként egyszer fut le az új image-dzsel, a forgalom átváltása előtt; ha egy migráció hibára fut, továbbra is a régi verzió
  szolgál ki.
- A `RAILPACK_SKIP_MIGRATIONS` kikapcsolja azt a második migrációt, amelyet a Railpack indítóscriptje minden induláskor lefuttatna. A script továbbra is linkeli a
  nyilvános lemezt, törli a gyorsítótárat, és a futó app változóival gyorsítótárazza a konfigurációt, az útvonalakat és a nézeteket.
- Az `APP_URL` az app `figala.app` címe. Miután bekötötted a saját domainedet, állítsd arra: `APP_URL = "https://www.example.com"`.
- Az `/up` a Laravel saját állapotjelző útvonala.

Az állapot-ellenőrzésnek (`health`) 2xx választ kell adnia, amikor az app készen áll; addig nem kerül forgalom az új verzióra.

## Laravel a Figalán

- **A munkamenetek, a gyorsítótár és a várólista** egy új Laravel appban az adatbázist használják, ezért minden további nélkül működnek.
- **Artisan parancsok:** a `figala run -- php artisan tinker` a saját gépeden fut a szolgáltatás változóival, és egy alagúton keresztül éri el
  az adatbázist.
- **A várólista háttérfolyamata (worker)** (a Pro csomagtól) egy második szolgáltatás ugyanabban a `figala.toml` fájlban, `type = "worker"` beállítással, ugyanazokkal az `[env]` értékekkel és
  ezzel az indítóparanccsal: `start = "php artisan queue:work --max-time=3600"`.
- **Az ütemező** egy időzített feladatként futó szolgáltatás: `type = "cron"`, `schedule = "*/5 * * * *"` és `command = "php artisan schedule:run"`. Az ütemezések UTC szerint értendők.
- **A feltöltött fájlok** egy telepítés után nem maradnak meg az app lemezén: használj [fájltárat](../storage.md) a Laravel `s3` lemezével
  (`league/flysystem-aws-s3-v3`), vagy egy kötetet.
- **E-mail:** kapcsold be az [app-levelet](../email.md), és állítsd be ezeket: `MAIL_MAILER = "smtp"` és `MAIL_URL = "${{mail.SMTP_URL}}"`.

## Környezeti változók

- A `figala env set KEY=value` paranccsal vagy a `set_env` eszközzel (MCP) állíthatod be őket; a `${{db.DATABASE_URL}}` formájú hivatkozások a
  projekt erőforrásaira mutatnak. Bővebben: [Változók és titkok](../variables.md).
- Egy új változó titok (maszkolva van, és többé nem jelenik meg), kivéve, ha a nevének nyilvános előtagja van. A `VITE_` változók nyilvánosak, és
  a build is megkapja őket.

## Mennyi ideig tart

A tesztappunk 2026-12-24-én 7 perc 39 másodperc alatt jutott el a `figala deploy` parancstól az élő címig, egy új projekt első buildjeként: a PHP
a bővítményeivel, a Node, a Composer- és npm-csomagok, valamint a Vite build mind üres buildtárból indulnak. Ugyanez az app
változtatás nélkül újra telepítve 1 percet vett igénybe.

## Ha nem sikerül

- A `figala deploy --json` visszaadja az okot és a javítást; egy ügynök az `explain_failure` eszközt hívja.
- A leggyakoribb okok: a `could not find driver` azt jelenti, hogy az `ext-pdo_pgsql` hiányzik a `composer.json` fájlból; a `No application encryption key`
  azt jelenti, hogy sem az `APP_KEY`, sem az `APP_SECRET` nincs beállítva; ha a `composer.lock` a `composer.json` fájlban megadottnál újabb PHP verzióval készült, a
  `composer install` leáll.
- Naplók: `figala logs --since 1h` (az app) és `figala logs --build` (az utolsó build).
- A számok, amelyekbe minden appnak bele kell férnie (kérésméret, buildmemória, a sandbox): [Korlátok](../limits.md).
