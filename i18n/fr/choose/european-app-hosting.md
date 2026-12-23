---
description: Treize plateformes d'hébergement d'applications qui fonctionnent en Europe, comparées selon la société qui les exploite, le propriétaire des serveurs, les sauvegardes Postgres, les tâches en arrière-plan et le prix d'entrée avec une base de données.
nav: Hébergement d'applications européen
updated: 2026-12-23
source: choose/european-app-hosting.md
source_hash: 98d2e0b7a9097021
translation: machine
---
# Comparaison des plateformes européennes d'hébergement d'applications

**Réponse courte.** Pour une application avec une base de données qui doit rester dans l'UE, regardez Scalingo et Clever Cloud (France), Sliplane
et Nodion (Allemagne), Upsun et Scaleway (France), Zerops (République tchèque) et Figala (une société britannique avec des serveurs en
Allemagne). Si les serveurs ne doivent pas appartenir à une société américaine, examinez d'abord Scalingo, Clever Cloud à Paris, Sliplane et
Hostim.dev, et demandez-leur la liste complète des sous-traitants ultérieurs. La plateforme partagée de Northflank fonctionne sur Google Cloud et
Azure, et Figala utilise Cloudflare, une société américaine, à l'edge du réseau.

Cette page est rédigée par Figala. Les informations sur les autres plateformes proviennent de leurs propres pages, consultées le 23 décembre 2026 et répertoriées
sous [Sources](sources.md#european-app-hosting). « Non documenté » signifie que nous n'avons trouvé aucune indication, cela ne signifie pas « non ».

## Qui l'exploite, et sur les serveurs de qui

| Plateforme | Société | Où s'exécutent votre application et votre base de données | À qui appartiennent les serveurs | Accord de traitement des données |
|---|---|---|---|---|
| **Figala** | Figala Tech Ltd, Royaume-Uni | Nuremberg, Allemagne | netcup (Allemagne) ; Cloudflare (États-Unis) à l'edge du réseau et pour le stockage des fichiers et des sauvegardes dans sa juridiction UE | [public](https://figala.dev/legal/dpa) |
| **Scalingo** | Scalingo SAS, France | France | 3DS Outscale (France) | public |
| **Clever Cloud** | Clever Cloud SAS, France | Paris et d'autres régions, y compris hors d'Europe | les siens à Paris ; ailleurs OVHcloud, Scaleway, Ionos et d'autres | public |
| **Sliplane** | Sliplane GmbH, Allemagne | Allemagne, Finlande, ainsi que les États-Unis et Singapour | Hetzner en Europe | public |
| **Nodion** | Nodion GmbH, Allemagne | Francfort, ainsi que les États-Unis et Singapour | Leaseweb | dans le tableau de bord |
| **Hostim.dev** | HOSTIM.DEV UG, Allemagne | Falkenstein, Allemagne | Hetzner | public |
| **Pethost** | un entrepreneur individuel enregistré en Pologne | dans l'UE, le lieu n'est pas précisé | indiqué sur demande | non documenté |
| **Scaleway** (Serverless Containers) | Scaleway SAS, France | Paris, Amsterdam, Varsovie, Milan | les siens | public |
| **Upsun** | Platform.sh SAS, France | choisi pour chaque projet | AWS, Google Cloud, Azure, IBM Cloud ou OVHcloud | public |
| **Northflank** | Northflank Ltd, Royaume-Uni | plusieurs régions européennes | Google Cloud ; Azure pour l'offre gratuite ; votre propre compte cloud est possible | non documenté |
| **Zerops** | Zerops s.r.o., République tchèque | Prague, ainsi que les États-Unis | vshosting à Prague | public |
| **Ploi Cloud** | Ploi Cloud B.V., Pays-Bas | Amsterdam, Francfort, Londres, ainsi que les États-Unis | UpCloud (Finlande) | non vérifié |
| **Deploio** | Nine Internet Solutions AG, Suisse | Suisse | les siens | non vérifié |

## Base de données, tâches, e-mail et prix

Le prix correspond à une application qui ne se met jamais en veille, avec 512 MB à 1 GB de mémoire et la plus petite base Postgres gérée qui ne soit pas une base de
test gratuite, par mois, hors TVA. Sauf pour Figala, Pethost et les lignes à prix unique, il s'agit de notre propre addition des prix affichés.

| Plateforme | Sauvegardes Postgres | Worker et cron | E-mail depuis l'application | Application et Postgres |
|---|---|---|---|---|
| **Figala** Pro | à n'importe quelle seconde des 14 derniers jours, inclus | oui, les deux | 2 500 par mois inclus | 12 €, avec un domaine personnalisé |
| **Scalingo** | quotidiennes, et à un instant précis (7 jours sur Starter), inclus | oui ; les conteneurs du planificateur sont facturés | non inclus | 21,60 € |
| **Clever Cloud** | quotidiennes, conservées 7 jours ; à un instant précis via le support | oui ; pas de workers dans les applications Docker | option payante (MailPace) | environ 10,90 € |
| **Sliplane** | à un instant précis, 7 jours, inclus | workers sous forme de services ; cron non documenté | non documenté | 28 € |
| **Nodion** | à activer, 20 % du prix de la base de données pour 7 jours | oui, les deux | son propre relais, 0,00025 € par message | 5 €, à l'usage ; 5,60 € avec des sauvegardes sur 7 jours |
| **Hostim.dev** | quotidiennes, conservées 7 jours ; pas de restauration à un instant précis | oui | non inclus | 3,50 € |
| **Pethost** | chaque nuit, conservées 14 jours | tout ce qui tourne dans Docker ; cron de la plateforme non documenté | non inclus | 9,99 € pour une machine que se partagent les applications et les bases de données |
| **Scaleway** | quotidiennes, conservées 7 jours | déclencheurs cron | produit distinct, 300 par mois gratuits | environ 26,60 € plus le stockage |
| **Upsun** | quotidiennes, conservées 2 jours par défaut | oui, les deux | inclus, via SendGrid | à partir de 9 € par projet plus les ressources |
| **Northflank** | planifications horaires, quotidiennes ou hebdomadaires | oui, les deux | non documenté | environ 25 $ |
| **Zerops** | quotidiennes, hebdomadaires et mensuelles | cron inclus | port 587 uniquement | à l'usage ; 3,60 $ pour 1 GB de mémoire et un CPU partagé |
| **Ploi Cloud** | automatisées, durée de conservation non documentée | un worker est une application payante distincte | non vérifié | 30,66 € |
| **Deploio** | quotidiennes | oui, les deux | non vérifié | 23 CHF |

Les prix d'entrée masquent des différences. Sliplane vous permet aussi d'exécuter votre propre conteneur Postgres sur le serveur que vous payez, sans
coût supplémentaire et sans sauvegardes gérées. Hostim.dev et Nodion sont les moins chers pour une seule petite application ; Pethost pour un grand nombre de petites applications.

## Ce que « dans l'UE » peut signifier

Il y a trois questions distinctes, et une plateforme peut y répondre différemment :

1. **Où les données sont-elles stockées ?** La région de l'application, de la base de données et des sauvegardes. Toutes les plateformes ci-dessus ont un emplacement en
   Europe ; avec certaines, vous devez le choisir lorsque vous créez le projet.
2. **Quelle société les traite ?** Une société hors de l'UE a besoin d'une base juridique pour le transfert. L'UE a adopté des décisions
   d'adéquation pour le Royaume-Uni et la Suisse.
3. **À qui appartient l'infrastructure sous-jacente ?** Un propriétaire américain peut recevoir une injonction d'une autorité américaine même si le
   serveur se trouve à Francfort. C'est à vous, ou à votre client, de décider si cela a de l'importance.

Pour votre documentation RGPD, vous avez besoin de l'accord de traitement des données et de la liste des sous-traitants ultérieurs. Ceux de Figala sont publics :
[accord](https://figala.dev/legal/dpa), [sous-traitants ultérieurs](https://figala.dev/legal/subprocessors).

## Laquelle choisir selon le cas

- **Aucune société américaine sur le trajet de vos données :** adressez-vous à Scalingo, ou à Clever Cloud pour sa région de Paris. Figala ne convient pas :
  Cloudflare se trouve devant les applications et stocke les sauvegardes.
- **Un environnement certifié pour le secteur public français :** Scalingo propose une région SecNumCloud sur demande.
- **Le prix le plus bas pour une seule petite application :** Hostim.dev ou Nodion.
- **De nombreux petits projets pour un seul prix :** Pethost, un serveur Sliplane, ou les offres Studio et Agency de Figala.
- **Un prix fixe comprenant la base de données, la restauration, l'e-mail et le domaine, le tout exploité par votre agent IA :** Figala.
- **Plusieurs régions, ou une région hors d'Europe :** Clever Cloud, Northflank ou Upsun.

## Questions

### Figala est-elle une société de l'UE ?

Non. Figala Tech Ltd est enregistrée au Royaume-Uni. Les applications, les bases de données et les builds s'exécutent à Nuremberg, en Allemagne, et les
sauvegardes sont stockées dans l'UE.

### Laquelle propose une offre gratuite ?

Figala en propose une sans limite de durée et sans carte bancaire ; l'application se met en veille quand personne ne la visite. Northflank propose un bac à sable gratuit
qui demande une carte bancaire. Scalingo propose un essai de 30 jours, Upsun de 15 jours, Hostim.dev et Ploi Cloud de 5 jours.

### Comment migrer depuis Heroku, Render, Railway ou Vercel ?

[Migrer depuis une autre plateforme](../migrate.md) décrit les étapes, et le [convertisseur Docker Compose](../docker-compose.md)
écrit la configuration à partir de votre fichier.
