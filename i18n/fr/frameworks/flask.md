---
description: Déployer une application Flask avec PostgreSQL sur des serveurs situés dans l'UE : le figala.toml testé avec gunicorn, une commande de migration avant chaque mise en production, les en-têtes de proxy, les limites et que faire en cas d'échec.
updated: 2026-12-24
source: frameworks/flask.md
source_hash: 2830f9a0e0073faf
translation: machine
---
# Déployer Flask sur Figala

Figala exécute votre application Flask avec gunicorn sur des serveurs situés dans l'UE, avec une base de données PostgreSQL gérée, des domaines personnalisés et
l'e-mail. Ce guide a été vérifié avec Flask 3.1, gunicorn 27 et psycopg 3.3 sur Python 3.13 le 2026-12-24.

L'offre gratuite fait tourner une application avec sa propre base PostgreSQL, sans carte bancaire ; l'application se met en veille après 15 minutes sans requête et se réveille à
la suivante. Pro coûte 12 € par mois et par projet, hors TVA : pas de mise en veille, un domaine personnalisé, une restauration à n'importe quelle seconde des 14 derniers jours
([tarifs](https://figala.dev/pricing.md)).

## Déployer

- **Depuis votre dossier :** `npx figala deploy`. La CLI empaquette le dossier sans `.env*`, `.git` ni les paquets installés, lance le build et
  attend que l'application soit en ligne. Sans compte, elle déploie quand même et affiche un lien pour récupérer l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`) ; chaque push sur la branche
  déclenche un déploiement et, avec l'offre Pro, chaque pull request obtient une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **Depuis le modèle :** `figala templates deploy flask --repo my-app`.

Figala effectue le build avec Railpack : un `requirements.txt`, un `pyproject.toml` avec `uv.lock`, `poetry.lock` ou `pdm.lock`, ou un
`Pipfile` en fait une application Python. La version de Python provient de `.python-version` ou de `runtime.txt` ; sinon, c'est la 3.13.

## Configuration

Ce `figala.toml` à la racine du dépôt est celui que nous avons exécuté :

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

- `app:app` correspond au fichier et à la variable de votre application ; avec une factory, c'est `"app:create_app()"`.
- gunicorn doit figurer dans votre `requirements.txt` : `flask run` est le serveur de développement.
- `predeploy` s'exécute une fois par déploiement avec la nouvelle image, avant la bascule du trafic ; en cas d'échec, l'ancienne version continue
  de servir le trafic. Ici, c'est une commande de l'application elle-même (`@app.cli.command("migrate")`) ; avec Flask-Migrate, c'est `flask db upgrade`.

Le contrôle de santé (`health`) doit répondre 2xx lorsque l'application est prête ; d'ici là, aucun trafic n'est basculé vers la nouvelle version.
## Flask sur Figala

- **La base de données** est créée lors du premier déploiement, et `DATABASE_URL` est une adresse `postgresql://` normale, que psycopg 3
  accepte telle quelle. Avec SQLAlchemy et psycopg 3, remplacez `postgresql://` par `postgresql+psycopg://`.
- **HTTPS derrière le proxy :** Figala termine HTTPS au niveau de l'edge et transmet le schéma d'origine. Pour `url_for(..., _external=True)`
  et les redirections sécurisées, enveloppez l'application une seule fois :

  ```python
  from werkzeug.middleware.proxy_fix import ProxyFix

  app.wsgi_app = ProxyFix(app.wsgi_app, x_for=0, x_proto=1, x_host=0)
  ```

- **La clé de session :** `SECRET_KEY = { generate = "secret" }` sous `[services.web.env]` en crée une lors du premier déploiement et
  la conserve ensuite.
- **Mémoire :** chaque worker gunicorn est un processus distinct. Deux workers font tenir une petite application dans les 512 MB de l'offre gratuite ; ajoutez des threads
  (`--threads 4`) avant d'ajouter des workers.
- **Tâches en arrière-plan** (à partir de l'offre Pro) : un deuxième service avec son propre `start`, par exemple `celery -A app worker`, dans le même
  `figala.toml`. Le broker est un conteneur Valkey placé à côté, accessible à l'adresse `redis://cache:6379` :

  ```toml
  [services.cache]
  type = "worker"
  image = "docker.io/valkey/valkey:9.1.4"
  port = 6379
  size = "256mb"
  ```

- **Les fichiers téléversés** ne restent pas sur le disque de l'application après un déploiement : utilisez le [stockage de fichiers](../storage.md) ou un volume.

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP) ; les références de type `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet. En savoir plus : [Variables et secrets](../variables.md).
- Une nouvelle variable est un secret (masqué, jamais affiché de nouveau), sauf si son nom comporte un préfixe public.

## Combien de temps cela prend

Notre application de test est passée de `figala deploy` à une adresse en ligne en 2 minutes 27 secondes le 2026-12-24, dans un projet qui avait déjà effectué le build d'une application Python
auparavant. Le tout premier build d'un projet prend de 4 à 6 minutes, car il télécharge et décompresse l'image de build.

## En cas d'échec

- `figala deploy --json` renvoie la cause et un correctif ; un agent appelle `explain_failure`.
- Les causes les plus fréquentes : gunicorn est absent de `requirements.txt`, l'application écoute sur `127.0.0.1` au lieu de `0.0.0.0`, ou le nom du module
  dans `start` est incorrect.
- Journaux : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
- Les valeurs que chaque application doit respecter (taille des requêtes, mémoire de build, sandbox) : [Limites](../limits.md).
