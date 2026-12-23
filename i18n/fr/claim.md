---
description: Déployez un dossier avant d'avoir un compte Figala, puis récupérez l'application avec un lien de récupération ; les limites d'un déploiement avant connexion.
nav: Déployer avant de se connecter
updated: 2026-12-23
source: claim.md
source_hash: 9bff843631f19a1a
translation: machine
---
# Déployer avant de se connecter

Vous pouvez déployer un dossier avant d'avoir un compte. Le build et le lancement de l'application ont lieu immédiatement, mais seule la personne qui la récupère
peut l'ouvrir. C'est ainsi qu'un agent vous montre d'abord une application en ligne et vous demande de vous inscrire ensuite.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

L'outil `deploy` du serveur MCP local renvoie directement le lien de récupération (`claim_url`).

## Ce que vous pouvez faire avant de vous connecter

| Oui | Non |
|---|---|
| déployer le dossier, autant de fois que nécessaire | un domaine personnalisé |
| définir des variables | l'e-mail applicatif |
| une base de données | un volume |
| lire les logs | rendre l'application publique |

Un fichier `figala.toml` dans le dossier s'applique ici aussi, dans ces limites : les paramètres d'un seul service, une base Postgres et les
variables. Ce qui doit attendre votre connexion (services supplémentaires, volumes, stockage de fichiers, e-mail, domaines personnalisés) est laissé de côté, et
`config.warnings` dans le résultat nomme chaque partie concernée. La CLI le fait à partir de la version 0.3.0 ; les versions antérieures ignorent le fichier avant
la connexion.

L'adresse de l'application fonctionne dès le début, mais tout le monde, sauf la personne qui la récupère, voit une page neutre jusqu'à ce qu'elle soit récupérée.

## Les règles

- **Une heure.** Une application que personne ne récupère est supprimée au bout d'une heure.
- **Un lien de récupération fonctionne pendant 15 minutes.** En demander un nouveau (`figala claim`) annule le précédent ; un agent
  le crée donc lorsque vous êtes prêt à l'ouvrir.
- **Quiconque accepte le lien obtient l'application.** Ne le transférez pas ; un agent vous le donne tel quel et ne l'ouvre jamais
  lui-même.
- **Après la récupération**, l'application est un projet gratuit dans votre organisation personnelle, à l'adresse de votre choix
  (`<name>.figala.app`) ; après un bref contrôle du contenu, tout le monde peut l'ouvrir. Aucune carte n'est nécessaire. L'accès temporaire
  de l'agent prend fin : pour continuer, il se connecte (`figala login`).
- **Une limite quotidienne** s'applique par adresse réseau, et la plateforme peut refuser les déploiements avant connexion lorsqu'elle est
  très sollicitée (`sandbox.daily_limit`, `sandbox.no_capacity`). Les déploiements effectués après connexion n'ont pas de limite de ce type.

## Pour un agent

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

L'API sous-jacente : `POST https://api.figala.dev/v1/sandbox/deployments` sans authentification renvoie le déploiement
et un `agent_token` temporaire ; `PUT /v1/projects/{project_id}/config` avec ce jeton applique le texte d'un
fichier `figala.toml` ; `POST /v1/sandbox/deployments/{id}/claim` renvoie `claim_url`, `user_code`, `expires_in`
et `interval`. Interrogez `GET /v1/sandbox/deployments/{id}` toutes les `interval` secondes jusqu'à ce que `status` soit `claimed`. Le guide
de connexion complet pour les agents : `https://figala.dev/auth.md`.
