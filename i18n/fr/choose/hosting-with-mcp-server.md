---
description: Dix-sept plateformes d'hébergement dotées d'un serveur MCP officiel, comparées selon ce qu'un agent peut en faire : déployer un dossier local, lire les journaux, revenir en arrière, créer une base Postgres et la restaurer à un instant précis.
nav: Hébergement avec un serveur MCP
updated: 2026-12-23
source: choose/hosting-with-mcp-server.md
source_hash: ece929726d875520
translation: machine
---
# Hébergement d'applications avec un serveur MCP qui déploie, lit les journaux et revient en arrière

**Réponse courte.** Presque toutes les plateformes d'applications ont désormais un serveur MCP officiel, si bien qu'un agent comme Claude Code, Cursor ou
Codex peut déployer sur la plupart d'entre elles. Elles diffèrent par ce qui se passe en cas de problème. Pour revenir à une version
antérieure, nous avons trouvé un outil documenté chez Vercel, Pethost et Figala. Pour restaurer une base de données Postgres à un instant précis, nous
en avons trouvé un chez Railway, Fly.io, Sliplane et Figala. Si votre projet est un dossier sans dépôt Git, regardez du côté de Netlify,
Railway, Heroku, Koyeb, Pethost, Hostim.dev ou Figala.

Cette page est rédigée par Figala. Les faits concernant les autres plateformes proviennent de leur propre documentation, de leurs dépôts et de leurs paquets
publiés, consultés le 23 décembre 2026 et répertoriés sous [Sources](sources.md#hosting-with-an-mcp-server).

## La comparaison

**Oui** signifie qu'il existe pour cela un outil ou une déclaration du fournisseur. **En partie** signifie que cela fonctionne avec une restriction, expliquée
sous les tableaux. **Non documenté** signifie que nous n'avons trouvé aucune indication dans un sens ou dans l'autre : cela peut tout de même fonctionner.

### Déploiement, journaux et retour en arrière

| Plateforme | Déploie un dossier local | Journaux d'exécution et de build | Revient à une version antérieure |
|---|---|---|---|
| **Figala** | oui, le serveur local | les deux | oui, `rollback` |
| **Vercel** | en partie : contenu des fichiers, jusqu'à 300 fichiers et 4 MiB | les deux | oui, `request_rollback` |
| **Netlify** | oui | journaux des requêtes | non documenté |
| **Render** | non documenté | les deux | non documenté |
| **Railway** | oui, le serveur local | les deux | non documenté |
| **Fly.io** | non documenté | les deux | en partie : déployer un commit ou une image antérieurs |
| **Heroku** | oui, le serveur local | exécution | non documenté |
| **Cloudflare** | non documenté | les deux | oui pour Pages, par un outil général |
| **DigitalOcean** | non documenté | les deux | non documenté |
| **Northflank** | non documenté | oui, `diagnose` | non documenté |
| **Koyeb** | oui | les deux | non documenté |
| **Zeabur** | non documenté | les deux | non documenté |
| **Sliplane** | non documenté | exécution | en partie : déployer un tag d'image antérieur |
| **Clever Cloud** | non | exécution | en partie : déployer un commit antérieur |
| **Pethost** | oui | les deux | oui, `DeployProject` avec un déploiement antérieur |
| **Nodion** | en partie : un push vers son dépôt Git distant | oui | non documenté |
| **Hostim.dev** | oui | les deux | non documenté |

### Base de données et domaine

| Plateforme | Crée une base Postgres | Restaure Postgres à un instant précis | Ajoute un domaine personnalisé |
|---|---|---|---|
| **Figala** | oui | oui, dans une nouvelle base de données | oui |
| **Vercel** | non documenté | non documenté | oui |
| **Netlify** | en partie : instructions uniquement | non documenté | non documenté |
| **Render** | oui | non documenté | non documenté |
| **Railway** | oui | oui, avec l'offre Pro, si la fonction a été activée auparavant | oui, le serveur local |
| **Fly.io** | oui | oui, dans un nouveau cluster | non, les certificats sont en lecture seule |
| **Heroku** | en partie : un outil général pour les options | non documenté | non documenté |
| **Cloudflare** | non documenté (D1 est SQLite) | non documenté pour Postgres | oui |
| **DigitalOcean** | oui | non documenté | oui |
| **Northflank** | oui | non documenté | non documenté |
| **Koyeb** | non documenté | non documenté | non documenté |
| **Zeabur** | en partie : à partir d'un modèle | non documenté | oui |
| **Sliplane** | oui | oui, dans une nouvelle base de données | oui |
| **Clever Cloud** | oui, par un outil général | non documenté | oui, par un outil général |
| **Pethost** | oui | non documenté ; il restaure des instantanés | oui |
| **Nodion** | oui | non documenté | non documenté |
| **Hostim.dev** | oui | non | oui |

### Adresses

| Plateforme | Adresse du serveur ou commande |
|---|---|
| **Figala** | `https://mcp.figala.dev/mcp`, ou `figala mcp` sur votre ordinateur |
| **Vercel** | `https://mcp.vercel.com` |
| **Netlify** | `https://mcp.netlify.com/mcp`, ou `npx -y @netlify/mcp` |
| **Render** | `https://mcp.render.com/mcp` |
| **Railway** | `https://mcp.railway.com`, ou `railway mcp local` |
| **Fly.io** | `https://mcp.fly.io` |
| **Heroku** | `https://mcp.heroku.com/mcp`, ou `heroku mcp:start` |
| **Cloudflare** | `https://mcp.cloudflare.com/mcp` |
| **DigitalOcean** | `https://mcp.digitalocean.com/mcp` |
| **Northflank** | `https://mcp.northflank.com/mcp` |
| **Koyeb** | `npx -y @koyeb/mcp-server` |
| **Zeabur** | `npx @zeabur/mcp-server` |
| **Sliplane** | `https://mcp.sliplane.io` |
| **Clever Cloud** | installé depuis son dépôt |
| **Pethost** | `https://mcp.pethost.dev/mcp` |
| **Nodion** | `https://mcp.nodion.net/mcp` |
| **Hostim.dev** | `hostim mcp` |

Pour Scalingo, nous n'avons trouvé aucun serveur MCP officiel, ni dans sa documentation ni dans son organisation GitHub.

Une liste d'outils ne représente pas toute la plateforme. Render, par exemple, propose des rollbacks et la restauration à un instant précis dans son tableau de bord ;
les tableaux indiquent uniquement ce que font les outils MCP documentés. Railway a deux serveurs avec des outils différents. Cloudflare, Clever Cloud
et Northflank ont aussi un outil général qui peut atteindre une plus grande partie de leur API que les outils nommés.

## Ce qu'il faut vérifier avant de laisser un agent déployer

1. **Voit-il vos fichiers ?** Un serveur distant ne peut pas lire votre ordinateur. Soit le projet se trouve dans un dépôt Git, soit vous
   avez besoin d'un serveur local ou d'une CLI.
2. **Peut-il lire la raison de l'échec d'un déploiement ?** Sans le journal de build et le journal d'exécution, l'agent devine.
3. **Peut-il annuler ?** Cherchez un rollback de l'application et une restauration de la base de données. Ce sont deux choses différentes : revenir
   à la version précédente ne ramène pas les lignes supprimées.
4. **Qui confirme une étape destructive ?** L'agent doit vous demander votre accord avant un rollback, une restauration ou une suppression.
5. **Qui peut dépenser ?** Avec une facturation à l'usage, un agent qui ajoute des services ou déploie en boucle modifie votre facture.
6. **Les secrets parviennent-ils au modèle ?** Tout ce qu'un outil renvoie entre dans le contexte du modèle.

## Comment cela fonctionne sur Figala

Les outils sont les mêmes sur les deux serveurs ; la [référence MCP](../mcp.md) les répertorie tous avec leurs paramètres.

| Étape | Outil |
|---|---|
| Déployer un dossier, un dépôt ou un modèle | `deploy` |
| Attendre le résultat, lire la cause d'un échec | `deployment_status`, `explain_failure` |
| Lire le journal d'exécution ou un journal de build | `logs` |
| Revenir à un déploiement antérieur | `rollback` (vous le confirmez) |
| Créer une base de données, l'interroger en lecture seule | `add_database`, `query_database` |
| Restaurer à un instant précis, dans une nouvelle base de données à côté de l'ancienne | `restore_database` |
| Ajouter un domaine, configurer l'envoi d'e-mails depuis l'application | `add_domain`, `mail_setup` |

- **Argent :** aucun outil Figala ne peut payer, changer d'offre ou supprimer un projet. L'agent vous donne un lien à la place. Une
  offre a un prix fixe, donc une boucle de déploiements ne modifie pas la facture.
- **Secrets :** aucun résultat ne contient la valeur d'un secret, un mot de passe ou un jeton.
- **Avant que vous ayez un compte :** le serveur local déploie d'abord le dossier et vous donne un lien pour récupérer l'application.
  [Déployer avant de se connecter](../claim.md).

Pour l'essayer, installez la CLI et ajoutez le serveur à Claude Code :

```bash
npm i -g figala
claude mcp add --scope user figala -- figala mcp
```

Les autres clients se trouvent sur [Connecter votre agent](../agents.md). Demandez ensuite :

<!-- prompt -->

> Déploie cette application sur Figala avec une base de données Postgres, et dis-moi quand elle est en ligne.

<!-- /prompt -->

## Quand une autre plateforme convient mieux

- **Votre application est un front-end Next.js qui a besoin d'un réseau edge ou de nombreuses régions :** Vercel. Figala fonctionne dans une seule région,
  Nuremberg.
- **Vous utilisez déjà Railway, Render ou Fly.io :** leurs serveurs couvrent les déploiements, les journaux et les bases de données. Un serveur MCP à lui seul
  n'est pas une raison de migrer.
- **Vous développez sur Workers :** Cloudflare.
- **Vous voulez un serveur entier pour de nombreux petits projets :** Pethost en vend à un prix fixe.

## Questions

### Un serveur MCP est-il préférable à une CLI pour un agent ?

Pour un agent dans un terminal, les deux sont proches : il peut tout aussi bien exécuter une CLI avec une sortie JSON. Un serveur MCP est utile là où
il n'y a pas de terminal (claude.ai, ChatGPT), et il décrit lui-même ses outils au modèle. Figala a les deux, avec les mêmes
fonctions.

### L'agent peut-il revenir en arrière de lui-même ?

Sur Figala, il peut lancer le rollback, et vous le confirmez. Claude Code vous demande votre accord à chaque appel ; dans une exécution sans intervention humaine, il
refuse l'étape, et rien ne change.

### Quels clients fonctionnent ?

Tout client qui prend en charge MCP via HTTP ou stdio. Nous avons vérifié Figala avec Claude Code, Codex et claude.ai.
