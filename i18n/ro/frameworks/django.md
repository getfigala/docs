---
description: Implementați (deploy) o aplicație Django cu PostgreSQL pe servere din UE: fișierul figala.toml testat, cu gunicorn, WhiteNoise și migrări, o cheie secretă generată, CSRF în spatele proxy-ului, utilizatorul admin, limitele și ce este de făcut în caz de eșec.
updated: 2026-12-24
source: frameworks/django.md
source_hash: 1e29f5a3093919e2
translation: machine
---
# Implementați (deploy) Django pe Figala

Figala rulează aplicația dumneavoastră Django cu gunicorn pe servere din UE, cu o bază de date PostgreSQL administrată, domenii proprii și
e-mail. Acest ghid a fost verificat cu Django 6.1, gunicorn 27 și psycopg 3.3 pe Python 3.13 la 2026-11-19.

Planul gratuit rulează o aplicație cu propria bază de date PostgreSQL, fără card; aplicația intră în repaus după 15 minute fără cereri și repornește la
următoarea cerere. Pro costă €12 pe lună per proiect, fără TVA: fără repaus, un domeniu propriu, restaurare la orice secundă din ultimele 14 zile
([prețuri](https://figala.dev/pricing.md)).

## Implementare (deploy)

- **Din folderul dumneavoastră:** `npx figala deploy`. CLI împachetează folderul fără `.env*`, `.git` și pachetele instalate, îi face build-ul și
  așteaptă până când aplicația este online. Fără un cont, o implementează oricum și afișează un link pentru revendicarea aplicației.
- **Din GitHub:** conectați repository-ul (`figala git connect owner/name` sau `connect_git`); fiecare push pe branch
  declanșează o implementare, iar cu planul Pro fiecare pull request primește o previzualizare cu propria adresă.
- **Cu agentul dumneavoastră AI:** cereți-i să pună aplicația online pe Figala și dați-i `https://figala.dev/agents.md`.
- **Din șablon:** `figala templates deploy django --repo my-app`.

Figala face build-ul cu Railpack: un `requirements.txt`, un `pyproject.toml` cu `uv.lock`, `poetry.lock` sau `pdm.lock` ori un
`Pipfile` face ca aplicația să fie tratată ca aplicație Python. Versiunea Python provine din `.python-version` sau `runtime.txt`; altfel, este 3.13.

## Configurare

Acest `figala.toml` din rădăcina repository-ului este cel folosit de șablon (în șablon, `predeploy` reîncearcă în plus de două ori, deoarece o bază de date
creată cu un minut în urmă poate încă să repornească):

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

- `config.wsgi` este pachetul care conține fișierul dumneavoastră `wsgi.py`.
- `predeploy` rulează o singură dată per implementare, cu imaginea nouă, înainte de comutarea traficului; dacă o migrare eșuează, versiunea veche
  continuă să servească traficul.
- Cheia secretă generată este creată la prima implementare și rămâne aceeași ulterior.

Verificarea de stare (`health`) trebuie să răspundă cu 2xx când aplicația este pregătită; până atunci, traficul nu este comutat către versiunea nouă.
## Django pe Figala

- **Setările care contează** în spatele proxy-ului Figala:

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

  Dacă folosiți un domeniu propriu, adăugați-l în `CSRF_TRUSTED_ORIGINS`; altfel, formularul de autentificare din admin răspunde cu 403.
- **Baza de date:** `DATABASE_URL` este o adresă `postgresql://` obișnuită; `dj-database-url` sau câteva linii cu `urllib.parse` o transformă
  în intrarea `DATABASES`.
- **Fișierele statice:** WhiteNoise le servește din aplicație (`whitenoise.middleware.WhiteNoiseMiddleware` imediat după
  `SecurityMiddleware`); `collectstatic` rulează în timpul build-ului.
- **Utilizatorul admin:** `figala run -- python manage.py createsuperuser` rulează comanda pe calculatorul dumneavoastră cu variabilele
  serviciului și accesează baza de date printr-un tunel.
- **Fișierele media încărcate** nu rămân pe discul aplicației după o implementare: folosiți [stocarea de fișiere](../storage.md) cu
  `django-storages` sau un volum.
- **Celery** (începând cu planul Pro): un al doilea serviciu cu `start = "celery -A config worker"` în același `figala.toml`; brokerul este un
  container Valkey alături de acesta, ca în [ghidul Flask](flask.md#flask-on-figala).

## Variabile de mediu

- Setați-le cu `figala env set KEY=value` sau `set_env` (MCP); referințele de tipul `${{db.DATABASE_URL}}` indică
  resursele proiectului. Mai multe: [Variabile și secrete](../variables.md).
- O variabilă nouă este un secret (mascată, nu mai este afișată niciodată), cu excepția cazului în care numele ei are un prefix public.

## Cât durează

Șablonul a ajuns online dintr-un folder în mai puțin de 5 minute, la un build fără cache (între 229 și 287 de secunde, 2026-11-19); build-urile ulterioare refolosesc
cache-ul.

## Când eșuează

- `figala deploy --json` returnează cauza și o remediere; un agent apelează `explain_failure`.
- Cele mai frecvente cauze: numele pachetului din `start` este greșit, `collectstatic` eșuează deoarece o setare are nevoie de o variabilă pe care build-ul nu o
  are (dați-i o valoare implicită) sau calea verificării de stare nu are bară oblică la final și răspunde cu o redirecționare.
- Loguri: `figala logs --since 1h` (aplicația) și `figala logs --build` (ultimul build).
- Valorile în care trebuie să se încadreze fiecare aplicație (dimensiunea cererii, memoria pentru build, sandbox-ul): [Limite](../limits.md).
