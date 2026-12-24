---
description: Implementați o aplicație Flask cu PostgreSQL pe servere din UE: fișierul figala.toml testat, cu gunicorn, o comandă de migrare înaintea fiecărei versiuni, anteturile de proxy, limitele și ce este de făcut când implementarea eșuează.
updated: 2026-12-24
source: frameworks/flask.md
source_hash: 2830f9a0e0073faf
translation: machine
---
# Implementarea (deployment) unei aplicații Flask pe Figala

Figala rulează aplicația dumneavoastră Flask cu gunicorn pe servere din UE, cu o bază de date PostgreSQL administrată, domenii proprii și
e-mail. Acest ghid a fost verificat cu Flask 3.1, gunicorn 27 și psycopg 3.3 pe Python 3.13 la 2026-12-24.

Planul gratuit rulează o aplicație cu propriul PostgreSQL, fără card; aplicația intră în repaus după 15 minute fără cereri și repornește la
următoarea cerere. Pro costă 12 € pe lună per proiect, fără TVA: fără repaus, un domeniu propriu, restaurare la orice secundă din ultimele 14 zile
([prețuri](https://figala.dev/pricing.md)).

## Implementare (deployment)

- **Din folderul dumneavoastră:** `npx figala deploy`. CLI împachetează folderul fără `.env*`, `.git` și pachetele instalate, îi face build-ul și
  așteaptă până când aplicația este online. Fără un cont, o implementează oricum și afișează un link pentru revendicarea aplicației.
- **Din GitHub:** conectați repository-ul (`figala git connect owner/name` sau `connect_git`); fiecare push pe branch
  declanșează o implementare, iar cu planul Pro fiecare pull request primește o previzualizare cu propria adresă.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy flask --repo my-app`.

Figala face build-ul cu Railpack: un `requirements.txt`, un `pyproject.toml` cu `uv.lock`, `poetry.lock` sau `pdm.lock` ori un
`Pipfile` o definește ca aplicație Python. Versiunea de Python provine din `.python-version` sau `runtime.txt`; în lipsa acestora, este 3.13.

## Configurare

Acest `figala.toml` din rădăcina repository-ului este cel pe care l-am rulat:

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

- `app:app` reprezintă fișierul și variabila aplicației dumneavoastră; cu o funcție factory este `"app:create_app()"`.
- gunicorn trebuie să se afle în `requirements.txt`: `flask run` este serverul de dezvoltare.
- `predeploy` rulează o singură dată per implementare, cu imaginea nouă, înainte de comutarea traficului; dacă eșuează, versiunea veche continuă
  să servească traficul. Aici este o comandă a aplicației înseși (`@app.cli.command("migrate")`); cu Flask-Migrate este `flask db upgrade`.

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, traficul nu este comutat către versiunea nouă.
## Flask pe Figala

- **Baza de date** este creată la prima implementare, iar `DATABASE_URL` este o adresă `postgresql://` obișnuită, pe care psycopg 3
  o acceptă ca atare. Cu SQLAlchemy și psycopg 3, înlocuiți `postgresql://` cu `postgresql+psycopg://`.
- **HTTPS în spatele proxy-ului:** Figala încheie conexiunea HTTPS la edge și transmite mai departe schema originală. Pentru `url_for(..., _external=True)`
  și redirecționări securizate, încapsulați aplicația o singură dată:

  ```python
  from werkzeug.middleware.proxy_fix import ProxyFix

  app.wsgi_app = ProxyFix(app.wsgi_app, x_for=0, x_proto=1, x_host=0)
  ```

- **Cheia de sesiune:** `SECRET_KEY = { generate = "secret" }` sub `[services.web.env]` creează o cheie la prima implementare și
  o păstrează ulterior.
- **Memorie:** fiecare worker gunicorn este un proces separat. Doi workeri ai unei aplicații mici încap în cei 512 MB ai planului gratuit; adăugați fire de execuție
  (`--threads 4`) înainte de a adăuga workeri.
- **Procesare în fundal** (începând cu planul Pro): un al doilea serviciu cu propriul `start`, de exemplu `celery -A app worker`, în același
  `figala.toml`. Brokerul este un container Valkey aflat alături, accesibil la `redis://cache:6379`:

  ```toml
  [services.cache]
  type = "worker"
  image = "docker.io/valkey/valkey:9.1.4"
  port = 6379
  size = "256mb"
  ```

- **Fișierele încărcate** nu rămân pe discul aplicației după o implementare: folosiți [stocarea de fișiere](../storage.md) sau un volum.

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică
  resursele proiectului. Mai multe: [Variabile și secrete](../variables.md).
- O variabilă nouă este un secret (mascată, nu mai este afișată niciodată), cu excepția cazului în care numele ei are un prefix public.

## Cât durează

Aplicația noastră de test a ajuns de la `figala deploy` la o adresă online în 2 minute și 27 de secunde la 2026-12-24, într-un proiect în care se făcuse deja build-ul unei aplicații
Python. Primul build al unui proiect durează între 4 și 6 minute, deoarece descarcă și despachetează imaginea de build.

## Când eșuează

- `figala deploy --json` returnează cauza și o soluție; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: gunicorn lipsește din `requirements.txt`, aplicația ascultă pe `127.0.0.1` în loc de `0.0.0.0` sau numele modulului
  din `start` este greșit.
- Jurnale: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
- Valorile în care trebuie să se încadreze orice aplicație (dimensiunea cererilor, memoria pentru build, sandbox-ul): [Limite](../limits.md).
