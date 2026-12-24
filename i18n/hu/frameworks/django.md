---
description: Django alkalmazás telepítése PostgreSQL-lel az EU-ban lévő szerverekre: a tesztelt figala.toml gunicornnal, WhiteNoise-zal és migrációkkal, generált titkos kulcs, CSRF a proxy mögött, az admin felhasználó, a korlátok és a teendők hiba esetén.
updated: 2026-12-24
source: frameworks/django.md
source_hash: 1e29f5a3093919e2
translation: machine
---
# Django telepítése a Figalára

A Figala gunicornnal futtatja a Django alkalmazásodat az EU-ban lévő szervereken, menedzselt PostgreSQL-adatbázissal, saját domainekkel és
e-maillel. Ezt az útmutatót 2026-11-19-én ellenőriztük Django 6.1, gunicorn 27 és psycopg 3.3 verzióval, Python 3.13-on.

Az ingyenes csomag egy alkalmazást futtat saját PostgreSQL-lel, bankkártya nélkül; az alkalmazás 15 perc kérés nélküli idő után elalszik, és a
következő kérésre felébred. A Pro projektenként havi 12 €, áfa nélkül: nincs elalvás, van saját domain, és az utolsó 14 nap bármely másodpercére visszaállíthatsz
([árak](https://figala.dev/pricing.md)).

## Telepítés

- **A mappádból:** `npx figala deploy`. A CLI becsomagolja a mappát a `.env*`, a `.git` és a telepített csomagok nélkül, buildeli, és
  megvárja, amíg az alkalmazás él. Fiók nélkül is telepít, és kiír egy linket az alkalmazás átvételéhez.
- **GitHubról:** kösd be a repositoryt (`figala git connect owner/name` vagy `connect_git`); az ágra érkező minden push
  telepítést indít, a Pro csomaggal pedig minden pull request saját című előnézetet kap.
- **Az AI-ügynököddel:** kérd meg, hogy tegye ki az alkalmazást a Figalára, és add meg neki ezt: `https://figala.dev/agents.md`.
- **A sablonból:** `figala templates deploy django --repo my-app`.

A Figala a Railpackkel buildel: egy `requirements.txt`, egy `pyproject.toml` `uv.lock`, `poetry.lock` vagy `pdm.lock` fájllal, vagy egy
`Pipfile` alapján Python-alkalmazásként kezeli. A Python verziója a `.python-version` vagy a `runtime.txt` fájlból jön, ezek nélkül 3.13.

## Konfiguráció

A repository gyökerében lévő alábbi `figala.toml` az, amelyet a sablon is használ (ott a `predeploy` kétszer újra is próbálkozik, mert egy
egy perce létrehozott adatbázis még újraindulhat):

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
build = "python manage.py collectstatic --noinput"
start = "gunicorn config.wsgi --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "python manage.py migrate --noinput"
health = "/health/"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
DJANGO_SECRET_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

- A `config.wsgi` az a csomag, amelyben a `wsgi.py` fájlod van.
- A `predeploy` telepítésenként egyszer fut le az új image-dzsel, mielőtt a forgalom átvált; ha egy migráció hibára fut, a régi verzió
  szolgál ki tovább.
- A generált titkos kulcs az első telepítéskor jön létre, és utána változatlan marad.

Az állapot-ellenőrzésnek (`health`) 2xx kóddal kell válaszolnia, amikor az alkalmazás készen áll; addig nem kerül forgalom az új verzióra.
## Django a Figalán

- **A fontos beállítások** a Figala proxyja mögött:

  ```python
  import os

  SECRET_KEY = os.environ.get("DJANGO_SECRET_KEY", "")
  DEBUG = os.environ.get("DJANGO_DEBUG") == "1"
  ALLOWED_HOSTS = ["*"]  # Figala routes only your project's addresses to the app; list your domains if you like
  PUBLIC_URL = os.environ.get("FIGALA_PUBLIC_URL", "")
  CSRF_TRUSTED_ORIGINS = [PUBLIC_URL] if PUBLIC_URL else []
  SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
  SESSION_COOKIE_SECURE = CSRF_COOKIE_SECURE = not DEBUG
  ```

  Saját domain esetén vedd fel azt is a `CSRF_TRUSTED_ORIGINS` listába, különben az admin belépési űrlapja 403-mal válaszol.
- **Az adatbázis:** a `DATABASE_URL` egy szokásos `postgresql://` cím; a `dj-database-url` vagy néhány sor `urllib.parse` használatával
  alakítható a `DATABASES` bejegyzésévé.
- **Statikus fájlok:** a WhiteNoise az alkalmazásból szolgálja ki őket (`whitenoise.middleware.WhiteNoiseMiddleware` közvetlenül a
  `SecurityMiddleware` után); a `collectstatic` a buildben fut.
- **Az admin felhasználó:** a `figala run -- python manage.py createsuperuser` a te gépeden futtatja a parancsot a szolgáltatás
  változóival, és alagúton keresztül éri el az adatbázist.
- **A feltöltött médiafájlok** egy telepítés után nem maradnak meg az alkalmazás lemezén: használj [fájltárat](../storage.md) a
  `django-storages` csomaggal, vagy egy kötetet.
- **Celery** (a Pro csomagtól): egy második szolgáltatás `start = "celery -A config worker"` beállítással ugyanabban a `figala.toml` fájlban; a bróker egy
  mellette futó Valkey-konténer, ahogy a [Flask-útmutatóban](flask.md#flask-on-figala).

## Környezeti változók

- A `figala env set KEY=value` paranccsal vagy a `set_env` eszközzel (MCP) állítsd be őket; a `${{db.DATABASE_URL}}` formájú hivatkozások a
  projekt erőforrásaira mutatnak. Bővebben: [Változók és titkok](../variables.md).
- Egy új változó titok (maszkolva van, és többé nem jelenik meg), kivéve, ha a nevének nyilvános előtagja van.

## Mennyi ideig tart

A sablon egy mappából, hideg builddel kevesebb mint 5 perc alatt lett élő (229 és 287 másodperc között, 2026-11-19); a későbbi buildek újra felhasználják a
gyorsítótárat.

## Ha nem sikerül

- A `figala deploy --json` visszaadja az okot és a javítást; egy ügynök az `explain_failure` eszközt hívja.
- A leggyakoribb okok: hibás a csomag neve a `start` parancsban, a `collectstatic` hibára fut, mert egy beállításhoz olyan változó kell, amely a buildben
  nincs meg (adj neki alapértelmezett értéket), vagy az állapot-ellenőrzés útvonalának végéről hiányzik a perjel, és átirányítással válaszol.
- Naplók: `figala logs --since 1h` (az alkalmazás) és `figala logs --build` (az utolsó build).
- A számok, amelyekbe minden alkalmazásnak bele kell férnie (kérésméret, buildmemória, a sandbox): [Korlátok](../limits.md).
