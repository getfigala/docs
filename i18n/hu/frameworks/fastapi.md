---
description: FastAPI app telepítése PostgreSQL-lel EU-s szervereken: a kipróbált figala.toml uvicornnal, migrációk minden kiadás előtt, aszinkron kapcsolatok, korlátok, és mit tegyél, ha nem sikerül.
updated: 2026-12-24
source: frameworks/fastapi.md
source_hash: 48de3a528b0319dd
translation: machine
---
# FastAPI telepítése a Figalára

A Figala szerverként futtatja a FastAPI appodat az EU-ban, menedzselt PostgreSQL adatbázissal, saját domainekkel és e-maillel. Ezt az
útmutatót 2026-12-24-én ellenőriztük FastAPI 0.168, uvicorn 0.58 és asyncpg 0.32 verzióval, Python 3.13-on.

Az ingyenes csomag egy appot futtat saját PostgreSQL-lel, bankkártya nélkül; az app 15 perc kérés nélküli idő után elalszik, és a
következő kérésre felébred. A Pro ára projektenként havi €12, áfa nélkül: nincs elalvás, van saját domain, és visszaállítás az elmúlt 14 nap bármely másodpercére
([árak](https://figala.dev/pricing.md)).

## Telepítés

- **A mappádból:** `npx figala deploy`. A CLI becsomagolja a mappát a `.env*`, a `.git` és a telepített csomagok nélkül, buildeli, és
  megvárja, amíg az app él. Fiók nélkül is telepít, és kiír egy linket az app átvételéhez.
- **GitHubról:** kösd be a repositoryt (`figala git connect owner/name` vagy `connect_git`); az ágra érkező minden push
  telepítést indít, a Pro csomaggal pedig minden pull request saját című előnézetet kap.
- **Az AI-ügynököddel:** kérd meg, hogy tegye ki az appot a Figalára, és add meg neki ezt: `https://figala.dev/agents.md`.
- **A sablonból:** `figala templates deploy fastapi --repo my-app`.

A Figala a Railpackkel buildel: egy `requirements.txt`, egy `pyproject.toml` `uv.lock`, `poetry.lock` vagy `pdm.lock` fájllal, vagy egy
`Pipfile` alapján Python appként kezeli. A Python verziója a `.python-version` vagy a `runtime.txt` fájlból jön, ezek nélkül 3.13.

## Konfiguráció

A repository gyökerében lévő alábbi `figala.toml` az, amelyet mi is futtattunk:

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "uvicorn main:app --host 0.0.0.0 --port $PORT --forwarded-allow-ips '*'"
predeploy = "python migrate.py"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- A `main:app` az appod fájlja és változója; Python-csomag esetén például `app.main:app`.
- A `--forwarded-allow-ips '*'` hatására az uvicorn az eredeti sémát olvassa ki, így az átirányításokban és a `request.url` értékében `https` szerepel. Az appot csak
  a Figala proxyja és a projekt saját szolgáltatásai érik el, ezért itt biztonságos megbízni bennük.
- A `predeploy` telepítésenként egyszer fut le az új image-dzsel, mielőtt a forgalom átvált; ha hibázik, továbbra is a régi verzió
  szolgál ki. Alembic esetén ez `alembic upgrade head`.

Az állapot-ellenőrzésnek (`health`) 2xx választ kell adnia, amikor az app készen áll; addig a forgalom nem vált át az új verzióra.
## FastAPI a Figalán

- **Az adatbázis** az első telepítéssel jön létre, a `DATABASE_URL` pedig egy szokásos `postgresql://` cím. Az asyncpg
  változtatás nélkül elfogadja:

  ```python
  import os
  from contextlib import asynccontextmanager

  import asyncpg
  from fastapi import FastAPI


  @asynccontextmanager
  async def lifespan(app: FastAPI):
      app.state.pool = await asyncpg.create_pool(os.environ["DATABASE_URL"], min_size=1, max_size=5)
      yield
      await app.state.pool.close()


  app = FastAPI(lifespan=lifespan)


  @app.get("/health")
  async def health():
      await app.state.pool.fetchval("select 1")
      return {"ok": True}
  ```

- **Az SQLAlchemy** a címben várja a drivert: a beállításaidban cseréld le a `postgresql://` részt erre: `postgresql+asyncpg://` (aszinkron) vagy
  `postgresql+psycopg://`.
- **Több worker:** a `--workers 2` két processzt indít; mindegyiknek saját kapcsolatkészlete és saját memóriája van. Az ingyenes csomagban
  (512 MB) egy workerrel érdemes kezdeni.
- **Háttérmunka:** egy második szolgáltatás saját `start` paranccsal ugyanabban a `figala.toml` fájlban, vagy egy `cron` szolgáltatás. Az ingyenes csomagban
  egy webszolgáltatás és egy időzített feladat fér el; az állandóan futó háttérfolyamathoz (worker) Pro kell.
- **Vektoros keresés:** `extensions = ["pgvector"]` a `[databases.db]` alatt.
- **A WebSocket és a server-sent events** működik; küldj életjelet (heartbeat) legalább 30 másodpercenként.

## Környezeti változók

- Állítsd be őket a `figala env set KEY=value` paranccsal vagy a `set_env` eszközzel (MCP); a `${{db.DATABASE_URL}}` formájú hivatkozások a
  projekt erőforrásaira mutatnak. Bővebben: [Változók és titkok](../variables.md).
- Az új változó titok (kitakarva, később soha nem jelenik meg újra), kivéve, ha a nevének nyilvános előtagja van.

## Mennyi ideig tart

A tesztappunk 2026-12-24-én 5 perc 47 másodperc alatt jutott el a `figala deploy` parancstól az élő címig, üres build-tárral: az első
build letölti és kicsomagolja a build image-et és a Pythont. Ugyanennek az appnak a második telepítése, a telepített csomagok újrahasznosításával, 2 perc 3 másodpercig tartott.

## Ha nem sikerül

- A `figala deploy --json` visszaadja az okot és a javítást; az ügynök az `explain_failure` eszközt hívja.
- A leggyakoribb okok: az app a `127.0.0.1` címen figyel a `0.0.0.0` helyett, hibás a modul neve a `start` parancsban, vagy egy csomagnak olyan
  rendszerkönyvtár kell, amely nincs benne az image-ben (ilyenkor használj `Dockerfile` fájlt).
- Naplók: `figala logs --since 1h` (az app) és `figala logs --build` (az utolsó build).
- A számok, amelyekbe minden appnak bele kell férnie (kérésméret, build-memória, a sandbox): [Korlátok](../limits.md).
