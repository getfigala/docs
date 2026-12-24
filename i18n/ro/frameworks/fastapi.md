---
description: Implementați (deploy) o aplicație FastAPI cu PostgreSQL pe servere din UE: fișierul figala.toml testat cu uvicorn, migrări înainte de fiecare lansare, conexiuni asincrone, limite și ce este de făcut în caz de eșec.
updated: 2026-12-24
source: frameworks/fastapi.md
source_hash: 48de3a528b0319dd
translation: machine
---
# Implementați (deploy) FastAPI pe Figala

Figala rulează aplicația dumneavoastră FastAPI ca server în UE, cu o bază de date PostgreSQL administrată, domenii proprii și e-mail. Acest
ghid a fost verificat cu FastAPI 0.168, uvicorn 0.58 și asyncpg 0.32 pe Python 3.13 la 2026-12-24.

Planul gratuit rulează o aplicație cu propriul PostgreSQL, fără card; aplicația intră în repaus după 15 minute fără cereri și repornește la
următoarea cerere. Pro costă 12 € pe lună per proiect, fără TVA: fără repaus, un domeniu propriu, restaurare la orice secundă din ultimele 14 zile
([prețuri](https://figala.dev/pricing.md)).

## Implementare (deployment)

- **Din folderul dumneavoastră:** `npx figala deploy`. CLI împachetează folderul fără `.env*`, `.git` și pachetele instalate, îi face build-ul și
  așteaptă până când aplicația este online. Fără un cont, o implementează oricum și afișează un link de revendicare a aplicației.
- **Din GitHub:** conectați repository-ul (`figala git connect owner/name` sau `connect_git`); fiecare push pe branch
  declanșează o implementare (deployment), iar cu planul Pro fiecare pull request primește o previzualizare cu adresă proprie.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy fastapi --repo my-app`.

Figala face build-ul cu Railpack: un `requirements.txt`, un `pyproject.toml` cu `uv.lock`, `poetry.lock` sau `pdm.lock` ori un
`Pipfile` o definește ca aplicație Python. Versiunea de Python provine din `.python-version` sau `runtime.txt`, altfel este 3.13.

## Configurare

Acest `figala.toml` din rădăcina repository-ului este cel pe care l-am rulat:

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

- `main:app` reprezintă fișierul și variabila aplicației dumneavoastră; pentru un pachet este, de exemplu, `app.main:app`.
- `--forwarded-allow-ips '*'` face ca uvicorn să citească schema originală, astfel încât redirecționările și `request.url` să indice `https`. Numai
  proxy-ul Figala și serviciile proprii ale proiectului pot ajunge la aplicație, așa că este sigur să le acordați încredere aici.
- `predeploy` rulează o singură dată per implementare (deployment), cu noua imagine, înainte de comutarea traficului; dacă eșuează, versiunea veche continuă
  să servească traficul. Cu Alembic este `alembic upgrade head`.

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, traficul nu este comutat către noua versiune.
## FastAPI pe Figala

- **Baza de date** este creată la prima implementare (deployment), iar `DATABASE_URL` este o adresă `postgresql://` obișnuită. asyncpg o acceptă
  ca atare:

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

- **SQLAlchemy** are nevoie de driver în adresă: înlocuiți `postgresql://` cu `postgresql+asyncpg://` (asincron) sau
  `postgresql+psycopg://` în setările dumneavoastră.
- **Mai mulți workeri:** `--workers 2` pornește două procese; fiecare are propriul pool de conexiuni și propria memorie. În planul gratuit
  (512 MB), un singur worker este punctul de pornire potrivit.
- **Procesare în fundal:** un al doilea serviciu cu propriul `start` în același `figala.toml` sau un serviciu `cron`. Planul gratuit are loc
  pentru un serviciu web și un job cron; un worker permanent necesită Pro.
- **Căutare vectorială:** `extensions = ["pgvector"]` sub `[databases.db]`.
- **WebSocket și server-sent events** funcționează; trimiteți un heartbeat cel puțin la fiecare 30 de secunde.

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică
  resursele proiectului. Mai multe: [Variabile și secrete](../variables.md).
- O variabilă nouă este un secret (mascat, niciodată afișat din nou), cu excepția cazului în care numele ei are un prefix public.

## Cât durează

Aplicația noastră de test a ajuns de la `figala deploy` la o adresă online în 5 minute și 47 de secunde la 2026-12-24, cu un depozit de build gol: primul
build descarcă și despachetează imaginea de build și Python. A doua implementare (deployment) a aceleiași aplicații, cu reutilizarea pachetelor instalate, a durat 2 minute și 3 secunde.

## În caz de eșec

- `figala deploy --json` returnează cauza și o remediere; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: aplicația ascultă pe `127.0.0.1` în loc de `0.0.0.0`, numele modulului din `start` este greșit sau un pachet are nevoie de o
  bibliotecă de sistem care nu este în imagine (în acest caz, folosiți un `Dockerfile`).
- Loguri: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
- Valorile în care trebuie să se încadreze orice aplicație (dimensiunea cererii, memoria pentru build, sandbox-ul): [Limite](../limits.md).
