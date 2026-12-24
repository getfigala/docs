---
description: Déployer une application FastAPI avec PostgreSQL sur des serveurs dans l'UE : le figala.toml testé avec uvicorn, les migrations avant chaque mise en production, les connexions asynchrones, les limites et que faire en cas d'échec.
updated: 2026-12-24
source: frameworks/fastapi.md
source_hash: 48de3a528b0319dd
translation: machine
---
# Déployer FastAPI sur Figala

Figala exécute votre application FastAPI en tant que serveur dans l'UE, avec une base de données PostgreSQL managée, des domaines personnalisés et des e-mails. Ce
guide a été vérifié avec FastAPI 0.168, uvicorn 0.58 et asyncpg 0.32 sur Python 3.13 le 2026-12-24.

L'offre gratuite fait fonctionner une application avec son propre PostgreSQL, sans carte bancaire ; l'application se met en veille après 15 minutes sans requête et se réveille à
la suivante. Pro coûte 12 € par mois et par projet, hors TVA : pas de mise en veille, un domaine personnalisé, une restauration à n'importe quelle seconde des 14 derniers jours
([tarifs](https://figala.dev/pricing.md)).

## Déployer

- **Depuis votre dossier :** `npx figala deploy`. La CLI empaquette le dossier sans `.env*`, `.git` ni les paquets installés, lance le build et
  attend que l'application soit en ligne. Sans compte, elle déploie quand même et affiche un lien pour récupérer l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`) ; chaque push sur la branche
  déclenche un déploiement et, avec l'offre Pro, chaque pull request obtient une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **À partir du modèle :** `figala templates deploy fastapi --repo my-app`.

Figala effectue le build avec Railpack : un `requirements.txt`, un `pyproject.toml` avec `uv.lock`, `poetry.lock` ou `pdm.lock`, ou un
`Pipfile` en fait une application Python. La version de Python provient de `.python-version` ou de `runtime.txt` ; à défaut, c'est la 3.13.

## Configuration

Ce `figala.toml`, à la racine du dépôt, est celui que nous avons exécuté :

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

- `main:app` correspond au fichier et à la variable de votre application ; pour un package, c'est par exemple `app.main:app`.
- Avec `--forwarded-allow-ips '*'`, uvicorn lit le schéma d'origine, de sorte que les redirections et `request.url` indiquent `https`. Seuls
  le proxy de Figala et les services du projet lui-même peuvent atteindre l'application ; leur faire confiance est donc sûr ici.
- `predeploy` s'exécute une fois par déploiement avec la nouvelle image, avant la bascule du trafic ; en cas d'échec, l'ancienne version continue
  de servir le trafic. Avec Alembic, c'est `alembic upgrade head`.

Le contrôle de santé (`health`) doit répondre 2xx lorsque l'application est prête ; d'ici là, aucun trafic n'est basculé vers la nouvelle version.
## FastAPI sur Figala

- **La base de données** est créée lors du premier déploiement, et `DATABASE_URL` est une adresse `postgresql://` normale. asyncpg l'accepte
  telle quelle :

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

- **SQLAlchemy** a besoin du pilote dans l'adresse : remplacez `postgresql://` par `postgresql+asyncpg://` (asynchrone) ou
  `postgresql+psycopg://` dans vos paramètres.
- **Plus de workers :** `--workers 2` démarre deux processus ; chacun a son propre pool de connexions et sa propre mémoire. Avec l'offre gratuite
  (512 MB), un seul worker est le bon point de départ.
- **Travail en arrière-plan :** un deuxième service avec son propre `start` dans le même `figala.toml`, ou un service `cron`. L'offre gratuite permet
  un service web et une tâche cron ; un worker permanent nécessite Pro.
- **Recherche vectorielle :** `extensions = ["pgvector"]` sous `[databases.db]`.
- **Les WebSockets et les server-sent events** fonctionnent ; envoyez un heartbeat au moins toutes les 30 secondes.

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP) ; les références de type `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet. En savoir plus : [Variables et secrets](../variables.md).
- Une nouvelle variable est un secret (masqué, jamais réaffiché), sauf si son nom comporte un préfixe public.

## Combien de temps cela prend

Notre application de test est passée de `figala deploy` à une adresse en ligne en 5 minutes 47 secondes le 2026-12-24, avec un stockage de build vide : le premier
build télécharge et décompresse l'image de build et Python. Le deuxième déploiement de la même application, avec réutilisation des paquets installés, a pris 2 minutes 3 secondes.

## En cas d'échec

- `figala deploy --json` renvoie la cause et un correctif ; un agent appelle `explain_failure`.
- Les causes les plus fréquentes : l'application écoute sur `127.0.0.1` au lieu de `0.0.0.0`, le nom du module dans `start` est incorrect, ou un paquet a besoin d'une
  bibliothèque système qui n'est pas dans l'image (utilisez alors un `Dockerfile`).
- Logs : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
- Les valeurs que chaque application doit respecter (taille des requêtes, mémoire de build, sandbox) : [Limites](../limits.md).
