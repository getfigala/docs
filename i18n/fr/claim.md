---
description: Déployez un dossier avant d'avoir un compte Figala, puis récupérez l'application avec un lien de récupération ; les limites d'un déploiement avant connexion.
nav: Déployer avant de se connecter
updated: 2026-11-20
source: claim.md
source_hash: 54eeb118d927e7ed
translation: machine
---
# Déployer avant de se connecter

Vous pouvez déployer un dossier avant d'avoir un compte. L'application est construite et démarre aussitôt, mais seule la
personne qui la récupère peut l'ouvrir. C'est ainsi qu'un agent vous montre d'abord une application en ligne, puis vous
demande de créer un compte.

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
| lire les journaux | rendre l'application publique |

L'adresse de l'application fonctionne dès le départ, mais tant que l'application n'est pas récupérée, tout le monde, sauf
la personne qui la récupère, voit une page neutre.

## Les règles

- **Une heure.** Une application que personne ne récupère est supprimée au bout d'une heure.
- **Un lien de récupération est valable 15 minutes.** En demander un nouveau (`figala claim`) annule le précédent ; un
  agent le crée donc au moment où vous êtes prêt à l'ouvrir.
- **La personne qui accepte le lien obtient l'application.** Ne le transférez pas ; un agent vous le transmet sans le
  modifier et ne l'ouvre jamais lui-même.
- **Après la récupération**, l'application est un projet gratuit dans votre organisation personnelle, à l'adresse que
  vous choisissez (`<name>.figala.app`) ; après une courte vérification du contenu, tout le monde peut l'ouvrir. Aucune
  carte bancaire n'est nécessaire. L'accès temporaire de l'agent prend fin : pour continuer, il se connecte (`figala login`).
- **Une limite quotidienne** s'applique par adresse réseau, et la plateforme peut refuser les déploiements avant
  connexion lorsqu'elle est très sollicitée (`sandbox.daily_limit`, `sandbox.no_capacity`). Les déploiements effectués
  après connexion ne sont pas soumis à cette limite.

## Pour un agent

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

L'API sous-jacente : `POST https://api.figala.dev/v1/sandbox/deployments` sans authentification renvoie le déploiement
et un `agent_token` temporaire ; `POST /v1/sandbox/deployments/{id}/claim` renvoie `claim_url`, `user_code`, `expires_in`
et `interval`. Interrogez `GET /v1/sandbox/deployments/{id}` toutes les `interval` secondes jusqu'à ce que `status` vaille
`claimed`. Le guide complet de connexion pour les agents : `https://figala.dev/auth.md`.
