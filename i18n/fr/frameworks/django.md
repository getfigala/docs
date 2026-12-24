---
description: Déployer une application Django avec PostgreSQL sur des serveurs situés dans l'UE : le figala.toml testé avec gunicorn, WhiteNoise et les migrations, une clé secrète générée, CSRF derrière le proxy, l'utilisateur administrateur, les limites et que faire en cas d'échec.
updated: 2026-12-24
source: frameworks/django.md
source_hash: 1e29f5a3093919e2
translation: machine
---
# Déployer Django sur Figala

Figala exécute votre application Django avec gunicorn sur des serveurs situés dans l'UE, avec une base de données PostgreSQL managée, des domaines personnalisés et
des e-mails. Ce guide a été vérifié avec Django 6.1, gunicorn 27 et psycopg 3.3 sur Python 3.13 le 2026-11-19.

L'offre gratuite permet d'exécuter une application avec sa propre base PostgreSQL sans carte bancaire ; l'application se met en veille après 15 minutes sans requête et se réveille à
la requête suivante. L'offre Pro coûte 12 € par mois et par projet hors TVA : pas de mise en veille, un domaine personnalisé, une restauration à n'importe quelle seconde des 14 derniers jours
([tarifs](https://figala.dev/pricing.md)).

## Déployer

- **Depuis votre dossier :** `npx figala deploy`. La CLI empaquette le dossier sans `.env*`, `.git` ni les paquets installés, effectue le build et
  attend que l'application soit en ligne. Sans compte, elle déploie quand même et affiche un lien pour récupérer l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`) ; chaque push sur la branche
  déclenche un déploiement et, avec l'offre Pro, chaque pull request obtient une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **Depuis le modèle :** `figala templates deploy django --repo my-app`.

Figala effectue le build avec Railpack : un `requirements.txt`, un `pyproject.toml` avec `uv.lock`, `poetry.lock` ou `pdm.lock`, ou un
`Pipfile` en fait une application Python. La version de Python provient de `.python-version` ou de `runtime.txt` ; sinon, c'est la 3.13.

## Configuration

Ce `figala.toml` à la racine du dépôt est celui qu'utilise le modèle (son `predeploy` effectue aussi deux nouvelles tentatives, car une base de données
créée il y a une minute peut encore redémarrer) :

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

- `config.wsgi` est le paquet qui contient votre `wsgi.py`.
- `predeploy` s'exécute une fois par déploiement avec la nouvelle image, avant la bascule du trafic ; si une migration échoue, l'ancienne version
  continue de servir le trafic.
- La clé secrète générée est créée lors du premier déploiement et reste la même par la suite.

Le contrôle de santé (`health`) doit répondre avec un code 2xx lorsque l'application est prête ; d'ici là, aucun trafic n'est basculé vers la nouvelle version.
## Django sur Figala

- **Les réglages importants** derrière le proxy de Figala :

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

  Si vous utilisez un domaine personnalisé, ajoutez-le à `CSRF_TRUSTED_ORIGINS`, sinon le formulaire de connexion de l'administration répond 403.
- **La base de données :** `DATABASE_URL` est une adresse `postgresql://` normale ; `dj-database-url` ou quelques lignes avec `urllib.parse` la convertissent
  en entrée `DATABASES`.
- **Fichiers statiques :** WhiteNoise les sert depuis l'application (`whitenoise.middleware.WhiteNoiseMiddleware` juste après
  `SecurityMiddleware`) ; `collectstatic` s'exécute pendant le build.
- **L'utilisateur administrateur :** `figala run -- python manage.py createsuperuser` exécute la commande sur votre machine avec les variables
  du service et accède à la base de données par un tunnel.
- **Les médias téléversés** ne restent pas sur le disque de l'application après un déploiement : utilisez le [stockage de fichiers](../storage.md) avec
  `django-storages`, ou un volume.
- **Celery** (à partir de l'offre Pro) : un second service avec `start = "celery -A config worker"` dans le même `figala.toml` ; le broker est un
  conteneur Valkey à côté de celui-ci, comme dans le [guide Flask](flask.md#flask-on-figala).

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP) ; les références de type `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet. Pour en savoir plus : [Variables et secrets](../variables.md).
- Une nouvelle variable est un secret (masqué, jamais affiché de nouveau), sauf si son nom comporte un préfixe public.

## Durée du déploiement

Le modèle a été mis en ligne depuis un dossier en moins de 5 minutes avec un build à froid (229 à 287 secondes, 2026-11-19) ; les builds suivants réutilisent le
cache.

## En cas d'échec

- `figala deploy --json` renvoie la cause et un correctif ; un agent appelle `explain_failure`.
- Les causes les plus fréquentes : le nom du paquet dans `start` est incorrect, `collectstatic` échoue parce qu'un réglage a besoin d'une variable dont le build ne dispose
  pas (donnez-lui une valeur par défaut), ou le chemin du contrôle de santé n'a pas de barre oblique finale et répond par une redirection.
- Journaux : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
- Les valeurs que chaque application doit respecter (taille des requêtes, mémoire du build, sandbox) : [Limites](../limits.md).
