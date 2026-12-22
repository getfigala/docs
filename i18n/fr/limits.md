---
description: Toutes les limites de Figala au même endroit, en toute franchise : l'edge, la sandbox, les builds, la mémoire, les bases de données, les logs, l'e-mail, les noms, et ce que Figala ne fait pas.
updated: 2026-12-08
source: limits.md
source_hash: b5a93828f936e12d
translation: machine
---
# Limites

Ce que Figala ne peut pas faire, et les chiffres que votre application doit respecter. Les limites qui augmentent avec l'offre figurent sur la
[page des tarifs](https://figala.dev/pricing.md) ; cette page liste celles qui s'appliquent partout, et ce qu'il faut faire pour chacune.

## Requêtes (l'edge)

Chaque requête passe par l'edge de Cloudflare et par un Cloudflare Tunnel jusqu'aux serveurs de Nuremberg.

| Élément | Limite | Que faire |
|---|---|---|
| Corps de la requête | 100 MB | Envoyez les fichiers volumineux directement vers le [stockage de fichiers](storage.md#large-uploads) avec une URL présignée. |
| Délai avant le premier octet de la réponse | 125 secondes | Diffusez la réponse en streaming, ou déplacez le travail vers une [tâche ponctuelle](cli.md#figala-job) ou un worker et interrogez régulièrement son résultat. |
| SSE et WebSocket | restent ouverts, mais envoyez un signal de vie (heartbeat) au moins toutes les 30 secondes | Une connexion inactive est fermée par l'edge. |
| Cookies sous `figala.app` | non isolés entre les applications | `figala.app` ne figure pas encore sur la Public Suffix List : ne définissez jamais de cookie sur `figala.app` lui-même, et utilisez votre propre domaine pour une application avec connexion ou paiements. |
| L'adresse du visiteur | `CF-Connecting-IP` | La première entrée de `X-Forwarded-For` est écrite par le visiteur et peut être falsifiée. |

## La sandbox

Les applications et les builds s'exécutent sous gVisor, une sandbox placée entre votre code et le noyau du serveur.

- **Pas d'ICMP brut** : `ping` ne fonctionne pas depuis une application (un contrôle de disponibilité via HTTP, si).
- **Pas de Docker dans l'application**, pas de conteneurs privilégiés, pas de modules du noyau.
- **Les connexions sortantes sont en IPv4 uniquement**, et les ports 25, 465 et 587 sont fermés vers internet : envoyez le courrier via
  l'[e-mail applicatif](email.md) ou l'API HTTP d'un fournisseur.
- **La mémoire est une limite stricte.** Au-delà, l'application est redémarrée (`deploy.oom`) ; la facture n'augmente jamais.
- **Les images construites pour musl (Alpine) sont plus lentes** sous gVisor que les images glibc (Debian, Ubuntu) : préférez une image de base glibc.

## Builds

| Élément | Limite |
|---|---|
| Machine | 2 vCPU et 2 GiB de mémoire par build ; un build qui a besoin de plus échoue avec `build.oom` |
| Durée | 15 minutes (`build.timeout`) |
| Envoi (`figala deploy`) | 100 MB compressé, 1 GB décompressé, 100 000 fichiers |
| Attente d'un envoi | 24 heures pour son build |
| Minutes de build et builds simultanés | selon l'offre |

Le cache des dépendances accélère le build suivant ; le premier build d'un projet se fait à froid.

## Services

- **La mémoire** est partagée entre les services d'un projet, comptée comme taille × instances, dans la limite de l'offre (offre gratuite 512 MB, Pro
  1 GB, Business 4 GB, par exemple deux instances de 2 GB). Un service prend `256mb`, `512mb`, `1gb`, `2gb` ou `4gb` (`size` dans `figala.toml`).
- **0 à 10 instances** par service (`replicas`). Sans ce paramètre, c'est l'offre qui décide : sur Business, dans l'environnement de production,
  un service web, statique ou image sans volume exécute **2 instances sur des machines distinctes** ; tout le reste en exécute 1
  (préversions, workers, tâches cron, services avec un volume, toutes les autres offres). `replicas = 1` en exécute une. Un service avec un volume
  a une seule instance, et une nouvelle version la remplace après un court arrêt.
- **Cron** : les planifications comportent cinq champs, en UTC.
- **Tâches ponctuelles** : au plus trois à la fois par projet, chacune d'une heure au maximum.
- **Une seule région** : Nuremberg, Allemagne. Il n'y a ni seconde région ni fonction edge.

## Données

- **Une base de données par environnement** (Postgres ; MariaDB et Valkey à partir de l'offre Pro). La restauration à un instant précis est
  réservée à Postgres ; MariaDB restaure le dernier dump quotidien, Valkey le dernier instantané horaire.
- **Les bases de données des préversions** démarrent vides et ne sont pas sauvegardées.
- **Cinq buckets** par projet.
- **Les logs** sont conservés 30 jours ; l'offre gratuite peut effectuer des recherches sur le dernier jour. Au-delà du volume mensuel de logs de l'offre, une ligne sur dix est conservée
  jusqu'à la fin du mois ; l'application continue de fonctionner.

## E-mail

Uniquement transactionnel : pas de boîtes aux lettres, pas de transfert, pas de newsletters ni d'envois en masse. Un destinataire par message, 10 MB au
maximum, et un nombre mensuel selon l'offre. [E-mail applicatif](email.md#limits).

## Noms

- Le nom d'un projet comporte 3 à 24 caractères, celui d'un service ou d'une base de données 1 à 20 : `[a-z0-9-]`, commençant par une lettre, sans
  `--`. Un nom, une fois pris, l'est pour tout Figala, car il fait partie de l'adresse.
- Les noms comme `www`, `api`, `app`, `admin`, `status`, `mail`, `docs` sont réservés ; il en va de même pour tout nom de service qui commence
  par `pg-`.

## Support

Le support par e-mail se fait à `support@figala.dev`, depuis l'adresse de votre compte Figala (c'est ainsi que l'offre est
reconnue). Pro, Studio et Agency reçoivent une réponse sous 1 jour ouvré, Business sous 4 heures ouvrées et en tête de
file. Les heures ouvrées sont du lundi au vendredi, 9:00-17:00 heure de Hongrie (Europe/Budapest), hors jours fériés hongrois ;
un jour ouvré compte 8 heures ouvrées. L'offre gratuite n'a pas de support par e-mail : la documentation et l'explication de l'échec vous aident
(`figala deploy` l'affiche quand un déploiement échoue ; avec MCP, `explain_failure`). Une aide experte payante est disponible dans le tableau de bord, à côté d'un déploiement échoué.

Sur la page d'un déploiement échoué, le tableau de bord peut aussi demander à un système d'IA pourquoi il a échoué. Cette fonction est signalée comme IA, et le
modèle de langage (Anthropic, aux États-Unis) reçoit la fin des logs du déploiement, soit les 100 dernières lignes sans les secrets de votre
projet, ainsi que le diagnostic fondé sur des règles. Il répond dans votre langue et peut se tromper. Une réponse par
déploiement, au plus 10 par mois par organisation sans abonnement et 50 avec ; le compteur est remis à zéro le 1er
du mois (UTC). Les agents utilisent `explain_failure`, fondé sur des règles : ce sont eux-mêmes des modèles de langage.

## Ce que Figala ne fait pas

Les GPU et l'exécution de modèles d'IA, les fonctions edge, les conteneurs Windows, les boîtes aux lettres et le transfert d'e-mails, la gestion de votre zone DNS,
et le support téléphonique 24/7. Figala n'achète pas encore de domaines pour vous.
