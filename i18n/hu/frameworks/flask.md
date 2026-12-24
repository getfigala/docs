---
description: Flask app telepítése PostgreSQL-lel EU-s szervereken: a kipróbált figala.toml gunicornnal, migrációs parancs minden kiadás előtt, proxyfejlécek, korlátok és teendők hiba esetén.
updated: 2026-12-24
source: frameworks/flask.md
source_hash: 2830f9a0e0073faf
translation: machine
---
# Flask telepítése a Figalára

A Figala gunicornnal futtatja a Flask appodat EU-s szervereken, felügyelt PostgreSQL-adatbázissal, saját domainekkel és
e-maillel. Ezt az útmutatót Flask 3.1, gunicorn 27 és psycopg 3.3 verzióval, Python 3.13-on ellenőriztük 2026-12-24-én.

Az ingyenes csomag egy appot futtat saját PostgreSQL-lel, bankkártya nélkül; az app 15 perc kérés nélküli idő után elalszik, és
a következő kérésre felébred. A Pro projektenként havi 12 €, áfa nélkül: nincs alvás, van saját domain, és az utolsó 14 nap bármelyik másodpercére visszaállíthatsz
([árak](https://figala.dev/pricing.md)).

## Telepítés

- **A mappádból:** `npx figala deploy`. A CLI becsomagolja a mappát a `.env*`, a `.git` és a telepített csomagok nélkül, buildeli, és
  megvárja, amíg az app élő lesz. Fiók nélkül is telepíti, és kiír egy linket, amellyel átveheted az appot.
- **GitHubról:** kösd be a repót (`figala git connect owner/name` vagy `connect_git`); az ágra érkező minden push
  telepítést indít, a Pro csomaggal pedig minden pull request saját című előnézetet kap.
- **Az AI-ügynököddel:** kérd meg, hogy tegye ki az appot a Figalára, és add meg neki ezt: `https://figala.dev/agents.md`.
- **A sablonból:** `figala templates deploy flask --repo my-app`.

A Figala Railpackkel buildel: egy `requirements.txt`, egy `pyproject.toml` `uv.lock`, `poetry.lock` vagy `pdm.lock` fájllal, illetve egy
`Pipfile` alapján Python-appként kezeli. A Python verziója a `.python-version` vagy a `runtime.txt` fájlból jön, ezek nélkül 3.13.

## Konfiguráció

Ezt a `figala.toml` fájlt futtattuk, a repó gyökerében:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "gunicorn app:app --bind 0.0.0.0:$PORT --workers 2 --access-logfile -"
predeploy = "flask --app app migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- Az `app:app` az appod fájlja és változója; factory esetén `"app:create_app()"`.
- A gunicornnak szerepelnie kell a `requirements.txt` fájlodban: a `flask run` a fejlesztői szerver.
- A `predeploy` telepítésenként egyszer fut le az új image-dzsel, a forgalom átváltása előtt; ha hibára fut, továbbra is a régi verzió
  szolgál ki. Itt ez magának az appnak a parancsa (`@app.cli.command("migrate")`); Flask-Migrate esetén `flask db upgrade`.

Az állapot-ellenőrzésnek (`health`) 2xx választ kell adnia, amikor az app készen áll; addig nem kerül forgalom az új verzióra.
## Flask a Figalán

- **Az adatbázis** az első telepítéskor jön létre, a `DATABASE_URL` pedig egy szokásos `postgresql://` cím, amelyet a psycopg 3
  változtatás nélkül elfogad. SQLAlchemy és psycopg 3 használatakor cseréld a `postgresql://` részt erre: `postgresql+psycopg://`.
- **HTTPS a proxy mögött:** a Figala a peremen végződteti a HTTPS-t, és továbbítja az eredeti sémát. A `url_for(..., _external=True)`
  híváshoz és a biztonságos átirányításokhoz csomagold be egyszer az appot:

  ```python
  from werkzeug.middleware.proxy_fix import ProxyFix

  app.wsgi_app = ProxyFix(app.wsgi_app, x_for=0, x_proto=1, x_host=0)
  ```

- **A munkamenetkulcs:** a `[services.web.env]` alatti `SECRET_KEY = { generate = "secret" }` az első telepítéskor létrehoz egyet, és
  utána megtartja.
- **Memória:** minden gunicorn worker külön folyamat. Egy kis app két workerrel elfér az ingyenes csomag 512 MB memóriájában; előbb szálakat adj hozzá
  (`--threads 4`), és csak utána workereket.
- **Háttérmunka** (a Pro csomagtól): egy második szolgáltatás saját `start` paranccsal, például `celery -A app worker`, ugyanabban a
  `figala.toml` fájlban. A bróker egy mellette futó Valkey konténer, amely a `redis://cache:6379` címen érhető el:

  ```toml
  [services.cache]
  type = "worker"
  image = "docker.io/valkey/valkey:9.1.4"
  port = 6379
  size = "256mb"
  ```

- **A feltöltött fájlok** telepítés után nem maradnak meg az app lemezén: használj [fájltárat](../storage.md) vagy kötetet.

## Környezeti változók

- Állítsd be őket a `figala env set KEY=value` paranccsal vagy a `set_env` eszközzel (MCP); a `${{db.DATABASE_URL}}` formájú hivatkozások a
  projekt erőforrásaira mutatnak. Bővebben: [Változók és titkok](../variables.md).
- Az új változó titok (maszkolva van, és többé nem jelenik meg), kivéve, ha a nevének nyilvános előtagja van.

## Mennyi ideig tart

A tesztappunk 2 perc 27 másodperc alatt jutott el a `figala deploy` parancstól az élő címig 2026-12-24-én, egy olyan projektben, amely korábban már buildelt
Python-appot. Egy projekt legelső buildje 4-6 percig tart, mert letölti és kicsomagolja a build image-et.

## Ha hibára fut

- A `figala deploy --json` visszaadja az okot és egy javítást; az ügynök az `explain_failure` eszközt hívja.
- A leggyakoribb okok: a gunicorn hiányzik a `requirements.txt` fájlból, az app a `0.0.0.0` helyett a `127.0.0.1` címen figyel, vagy hibás a modul neve
  a `start` parancsban.
- Naplók: `figala logs --since 1h` (az app) és `figala logs --build` (az utolsó build).
- A számok, amelyekbe minden appnak bele kell férnie (kérésméret, buildmemória, a sandbox): [Korlátok](../limits.md).
