---
description: Variables d'environnement sur Figala : secrets par défaut, préfixes publics, valeurs pour le build, portées, références aux bases de données et aux autres services, secrets générés et variables automatiques.
nav: Variables et secrets
updated: 2026-11-20
source: variables.md
source_hash: aaa2802f7b5c4ef7
translation: machine
---
# Variables et secrets

La configuration qui n'est pas du code va dans des variables : clés, mots de passe, adresses, feature flags. Une nouvelle variable est un
**secret**, sauf si son nom commence par un préfixe public. La valeur d'un secret est chiffrée et masquée dans le journal de build, et elle n'est jamais
renvoyée par l'API, la CLI ou un outil MCP.

```bash
figala env set STRIPE_KEY --stdin < key.txt       # a secret, kept out of the process list
figala env set LOG_LEVEL=debug --plain            # not secret: it can be read back and pulled
figala env                                        # the list (secret values as null)
figala redeploy                                   # running services pick up the change
```

Avec MCP : `set_env` et `get_env`. Une modification prend effet au prochain déploiement ; `figala redeploy` déploie à nouveau la version
en ligne sans build.

## Préfixes publics et phase de build

Les variables dont le nom commence par `NEXT_PUBLIC_`, `VITE_`, `PUBLIC_`, `NUXT_PUBLIC_`, `REACT_APP_`, `EXPO_PUBLIC_` ou `GATSBY_`
ne sont pas secrètes et sont aussi transmises au build, car le framework les intègre au code que reçoit le navigateur.
Modifier l'une d'elles nécessite un nouveau build (`figala deploy` ou un push). Toute autre variable peut être mise à disposition du build avec
`--build`.

## Portées

Une variable appartient à un service (par défaut), à un environnement, à un projet ou à l'organisation (`--scope`). La portée la plus
restreinte l'emporte : la valeur d'un service remplace celle de l'environnement, qui remplace celle du projet.

```bash
figala env set SENTRY_DSN=https://… --scope project
```

## Références

Une valeur peut pointer vers une autre ressource du même environnement avec `${{name.KEY}}`. Elle est résolue à chaque déploiement
et a donc toujours la valeur actuelle ; une référence à un secret est elle-même un secret.

| Référence | Valeur |
|---|---|
| `${{db.DATABASE_URL}}` | la base de données `db` ([Bases de données](databases.md#the-variables-the-app-gets) liste toutes les clés) |
| `${{api.PRIVATE_URL}}` | `http://api` : le service `api` dans le réseau du projet |
| `${{web.PUBLIC_URL}}` | `https://<project>.figala.app` : l'adresse publique de `web` |
| `${{files.S3_BUCKET}}` | le bucket `files` et ses clés `S3_*` ([Stockage de fichiers](storage.md)) |
| `${{mail.SMTP_URL}}` | l'e-mail applicatif avec l'identifiant SMTP propre au service ([E-mail applicatif](email.md)) |

Une référence inconnue fait échouer le déploiement avec `deploy.variables_unresolved` ; la version précédente continue de tourner.

## Dans figala.toml

Les valeurs non secrètes et les références peuvent figurer dans le fichier ; les secrets, jamais.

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
| `FIGALA_ENVIRONMENT` | `production`, ou le nom de la préversion (`pr-12`) |
| `FIGALA_DEPLOYMENT_ID` | l'identifiant du déploiement en cours d'exécution |
| `FIGALA_PUBLIC_URL` | l'adresse publique du service, s'il en a une |

## Développement local

```bash
figala env pull .env.local     # the non-secret values into a file
figala run -- npm run dev      # the app's variables, secrets included, for one local command
```

`figala run` n'écrit pas les secrets sur le disque et accède à la base de données par un tunnel local.
