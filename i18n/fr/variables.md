---
description: Variables d'environnement sur Figala : secrets par défaut, préfixes publics, valeurs au moment du build, portées, références aux bases de données et à d'autres services, secrets générés et variables automatiques.
nav: Variables et secrets
updated: 2026-12-24
source: variables.md
source_hash: 5eac88416ac7b56f
translation: machine
---
# Variables et secrets

La configuration qui n'est pas du code va dans des variables : clés, mots de passe, adresses, feature flags. Une nouvelle variable est un
**secret**, sauf si son nom a un préfixe public : la valeur d'un secret est chiffrée, masquée dans le journal de build, et n'est pas
renvoyée lorsque vous listez les variables. [Comment les secrets sont traités](secrets.md) indique qui peut encore en lire un, et que faire en cas
de fuite.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

Avec MCP : `set_env` et `get_env`. Une modification prend effet au déploiement suivant ; `figala redeploy` déploie à nouveau la version
en ligne, sans build.

## Préfixes publics et moment du build

Les variables dont le nom commence par `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` ou `GATSBY_`
ne sont pas secrètes et sont aussi transmises au build, car le framework les place dans le code que reçoit le navigateur.
En modifier une nécessite un nouveau build (`figala deploy`, ou un push). Toute autre variable peut être mise à la disposition du build avec
`--build`.

## Portées

Une variable appartient à un service (par défaut), à un environnement, à un projet ou à l'organisation (`--scope`). La portée la plus étroite
l'emporte : la valeur d'un service remplace celle de l'environnement, qui remplace celle du projet.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Références

Une valeur peut pointer vers une autre ressource du même environnement avec `${{name.KEY}}`. Elle est résolue à chaque déploiement,
elle a donc toujours la valeur actuelle ; une référence à un secret est elle-même un secret.

| Référence | Valeur |
|---|---|
| `${{db.DATABASE_URL}}` | la base de données `db` ([Bases de données](databases.md#the-variables-the-app-gets) liste toutes les clés) |
| `${{api.PRIVATE_URL}}` | `http://api` : le service `api` à l'intérieur du réseau du projet |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app` : l'adresse publique de `web` |
| `${{files.S3_BUCKET}}` | le bucket `files` et ses clés `S3_*` ([Stockage de fichiers](storage.md)) |
| `${{mail.SMTP_URL}}` | l'e-mail applicatif avec les identifiants SMTP propres au service ([E-mail applicatif](email.md)) |

Une référence inconnue arrête le déploiement avant le début du build (`build.variables_unresolved`, avec le nom de la
référence) ; la version précédente continue de fonctionner.

## Dans figala.toml

Les valeurs non secrètes et les références peuvent se trouver dans le fichier ; les secrets, jamais.

```toml
[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
API_URL = "${{api.PRIVATE_URL}}"
SESSION_SECRET = { generate = "secret" }
NEXT_PUBLIC_SITE_NAME = "Harbour notes"
```

`{ generate = "secret" }` crée un secret aléatoire (64 caractères hexadécimaux) au premier déploiement et le conserve ensuite : les
modèles l'utilisent pour les clés de session et de chiffrement.

## Variables automatiques

Chaque service reçoit ces variables ; leurs noms sont réservés, comme tout nom qui commence par `FIGALA_`.

| Variable | Valeur |
|---|---|
| `PORT` | le port sur lequel l'application doit écouter, sur `0.0.0.0` |
| `HOSTNAME` | `0.0.0.0` |
| `FIGALA_ENVIRONMENT` | `production`, ou le nom de la préversion (preview) (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | l'identifiant du déploiement en cours d'exécution |
| `FIGALA_PUBLIC_URL` | l'adresse publique du service, s'il en a une |

## Développement local

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` n'écrit pas les secrets sur le disque et accède à la base de données par un tunnel local.
