---
description: Ce que la CLI Figala et les serveurs MCP envoient, et ce qu'ils n'envoient pas. Aucune télémétrie, aucun identifiant d'installation, aucun rapport de plantage ; les en-têtes exacts, ce qui quitte votre dossier lors d'un déploiement et la durée de conservation.
updated: 2026-12-24
source: telemetry.md
source_hash: a41c69dc55c08e98
translation: machine
---
# Ce que la CLI envoie

La CLI Figala ne comporte aucune télémétrie. Elle n'envoie ni événements d'utilisation, ni identifiant d'installation, ni rapports de plantage, et elle ne vérifie pas si des mises à jour sont disponibles. Il n'y a
rien à désactiver.

Elle se connecte à `api.figala.dev`, uniquement lorsqu'une commande a besoin de la plateforme : `figala help` et `figala --version` n'ouvrent aucune connexion
(mesuré avec la version 0.3.0 le 2026-12-24). Elle se connecte ailleurs dans deux cas : un déploiement depuis un dossier téléverse le paquet à
l'adresse indiquée par l'API, et `figala db connect`, `figala db shell` et `figala run` ouvrent un tunnel vers votre base de données.

## Avec chaque requête

- Un en-tête `User-Agent` : la version de la CLI, le système d'exploitation et la version de Node.js, par exemple `figala-cli/0.3.0 (linux; node 24.22.2)`.
- Votre jeton, si vous êtes connecté, et l'organisation dans laquelle vous travaillez.

Le journal des connexions (adresse IP, chemin, heure) est conservé pendant 30 jours, à des fins de sécurité et de dépannage.

## Avec un déploiement depuis un dossier

- Les fichiers du dossier, sauf ceux que `.gitignore` et `.figalaignore` excluent. `.git`, `node_modules`, `.figala` et tous les fichiers `.env*`
  restent toujours sur votre ordinateur.
- Sans compte ([déployer avant de se connecter](claim.md)), également la version de la CLI et le nom de l'agent qui l'exécute, si l'agent l'indique
  dans une variable d'environnement (`claude-code`, `codex`, `cursor`), sinon `figala-cli`. Avec votre adresse IP, ces données servent à appliquer la
  limite quotidienne, et elles sont supprimées au bout de 30 jours.

## Les serveurs MCP

- **Local** (`figala mcp`) : il s'agit de la CLI, donc tout ce qui précède s'applique. Il n'envoie ni votre conversation ni vos prompts ; un appel d'outil
  n'envoie que ses propres paramètres.
- **Hébergé** (`mcp.figala.dev`) : il reçoit les appels d'outils effectués par votre agent, avec leurs paramètres, et le nom du client que vous
  avez autorisé. Il ne peut voir ni votre ordinateur ni la conversation.

Les modifications effectuées par une personne ou par un agent figurent dans le journal d'audit de votre organisation pendant un an : quelle personne ou quel jeton, quoi, quand et depuis quelle
adresse IP.

## Sur votre ordinateur

- `.figala/` dans le projet : le projet auquel le dossier appartient. Avant la connexion, également le jeton de l'application temporaire.
- Le jeton de connexion dans le trousseau du système ; en l'absence de trousseau, dans un fichier que vous seul pouvez lire.

Le code source de la CLI et du serveur MCP local est public : [github.com/getfigala/cli](https://github.com/getfigala/cli). La liste complète
des données que nous traitons se trouve dans la [politique de confidentialité](https://figala.dev/legal/privacy).
