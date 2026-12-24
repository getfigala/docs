---
description: Exécutez votre propre instance d'Umami pour l'analyse d'audience web sur des serveurs situés dans l'UE : ce dont elle a besoin, ce qu'elle coûte par rapport à Umami Cloud et PikaPods, la configuration qui la déploie sur Figala et ce que l'offre gratuite en fait.
nav: Héberger Umami
updated: 2026-12-24
source: choose/host-umami.md
source_hash: b7a693a834197d4b
translation: machine
---
# Héberger Umami sur un serveur européen

**Réponse courte.** Umami est un outil d'analyse d'audience web sans cookies, sous licence MIT. Votre propre instance a besoin d'un conteneur avec environ
512 MB de mémoire et d'une base de données PostgreSQL. Sur Figala, le modèle démarre les deux sur des serveurs en Allemagne en deux minutes environ.
L'offre gratuite suffit pour l'essayer et pour un site qui a peu de visiteurs ; pour un site dont vous dépendez, prenez Pro, à 12 € par mois, où Umami
ne se met jamais en veille et a son propre domaine. Umami Cloud est le bon choix si vous ne voulez pas mettre à jour Umami vous-même, et PikaPods est
moins cher si vous vous occupez des sauvegardes.

Cette page est rédigée par Figala. Les informations sur Umami proviennent de sa documentation et de son code source, les prix proviennent des
pages des fournisseurs eux-mêmes, consultées le 24 décembre 2026 et répertoriées dans les [Sources](sources.md#host-umami).

## Ce dont Umami a besoin

| Besoin | Raison |
|---|---|
| Un conteneur avec environ 512 MB de mémoire | le script de suivi, l'adresse de collecte et le tableau de bord forment un seul programme |
| PostgreSQL 12.14 ou version ultérieure | Umami 3 ne prend en charge que PostgreSQL |
| Un `APP_SECRET` fixe | il signe les connexions, et les numéros de session anonymes sont créés avec lui ; Umami ne démarre pas sans lui |
| `TWO_FACTOR_ENCRYPTION_KEY` | uniquement pour la connexion avec un second facteur |
| Une adresse HTTPS publique | chaque page de votre site charge le script depuis cette adresse et lui envoie les visites |

Il n'a besoin ni d'un volume ni d'un service d'e-mail.

## Ce que cela coûte

Par mois, hors TVA, pour une instance d'Umami et sa base de données :

| Où | Prix | Ce qu'il faut savoir |
|---|---|---|
| **Figala** Free | 0 € | se met en veille sans visiteurs ([ce que cela signifie](#what-the-free-plan-does-with-it)) ; base de données de 500 MB, une sauvegarde quotidienne conservée 3 jours |
| **Figala** Pro | 12 € | ne se met jamais en veille, votre propre domaine ; Postgres revient à n'importe quelle seconde des 14 derniers jours |
| **Umami Cloud** Hobby | $0 | 1 site web, 100,000 événements par mois, données conservées 6 mois |
| **Umami Cloud** Pro | $20 | 20 sites web, 1 million d'événements par mois, données conservées 2 ans |
| **PikaPods** | à partir de $2.75 | mises à jour incluses ; les sauvegardes nocturnes vont dans un stockage S3 que vous fournissez |
| **Sliplane** serveur Starter | 9 € | votre propre conteneur Postgres sur le même serveur, sans sauvegardes gérées |

Umami Cloud et PikaPods proposent tous deux une région UE et une région États-Unis. Votre propre instance d'Umami n'a aucune limite sur le nombre de sites web ni sur la durée
de conservation des données ; la limite est la taille de la base de données.

## Le déployer sur Figala

Le modèle se trouve à l'adresse [figala.dev/templates/umami](https://figala.dev/templates/umami). Avec la CLI :

```bash
npm i -g figala
figala login
figala templates deploy umami
```

Ou demandez-le à votre agent :

<!-- prompt -->

> Déploie le modèle Umami sur Figala avec une base de données Postgres, et donne-moi l'adresse.

<!-- /prompt -->

Voici ce que contient le modèle, si vous préférez le conserver dans votre propre dépôt :

```toml
[services.umami]
type = "image"
image = "ghcr.io/umami-software/umami:3.5.1"
primary = true
port = 3000
health = "/api/heartbeat"
size = "512mb"

[services.umami.env]
DATABASE_URL = "${{db.DATABASE_URL}}"
APP_SECRET = { generate = "secret" }
TWO_FACTOR_ENCRYPTION_KEY = { generate = "secret" }

[databases.db]
engine = "postgres"
```

Les deux secrets sont générés une seule fois et restent identiques à chaque déploiement. Lorsque nous avons mesuré le modèle, Umami était en ligne au bout de
98 secondes, tables créées.

Ensuite :

1. Ouvrez l'adresse. **Tant que vous ne l'ouvrez pas à tout le monde, seule votre organisation Figala peut la voir :** un nouvel Umami a
   l'identifiant bien connu `admin` / `umami`, et il demande un nouveau mot de passe à la première connexion.
2. Rendez l'adresse publique sur la page du projet, ou avec `figala protection off`. Les visiteurs de votre site ne peuvent charger le
   script qu'après cette étape.
3. Dans Umami, ajoutez votre site web et copiez son code de suivi dans le `<head>` de vos pages :

```html
<script defer src="https://stats.example.com/script.js" data-website-id="the-id-from-umami"></script>
```

`defer` est important : votre page n'attend jamais les statistiques.

## Ce que l'offre gratuite en fait

Avec l'offre gratuite, une application se met en veille après 15 minutes sans visiteur, et sa base de données avec elle. Pour l'analyse d'audience, cela signifie :

- **La première visite après une période calme réveille Umami.** La requête du script attend qu'Umami réponde, jusqu'à 60 secondes.
  Votre page ne l'attend pas, mais un visiteur qui part avant n'est pas compté.
- **Les moteurs de recherche et les bots ne le réveillent pas.** Umami ne les compte pas non plus.
- **Un site qui a toujours des visiteurs garde Umami éveillé.** Toutes les applications gratuites d'un même compte partagent 750 heures d'éveil par mois, un peu
  plus que ce dont une application a besoin pour un mois entier.
- **Après 7 jours sans aucun visiteur, le projet est mis en pause.** Vous le redémarrez dans le panneau ; les données restent.
- 10 GB de trafic par mois.

Si une visite manquante pose problème, utilisez Pro.

## Confidentialité

Umami ne dépose aucun cookie dans le navigateur. Sur Figala, il s'exécute à Nuremberg, en Allemagne, et les sauvegardes quotidiennes se trouvent dans un stockage de fichiers situé dans l'UE.
Chaque requête passe par le réseau de Cloudflare, une entreprise américaine, comme pour toute application sur Figala ;
la page [Confiance](https://figala.dev/trust) répertorie les entreprises impliquées. La documentation d'Umami indique elle-même que votre conformité au
RGPD dépend de la façon dont vous le configurez et l'utilisez, et que la nécessité d'un bandeau cookies dépend du reste de votre site.

Umami lit l'adresse et le pays du visiteur dans les en-têtes que Cloudflare ajoute ; il n'y a donc rien à configurer pour les
statistiques par pays.

## Migrer un Umami existant

Depuis votre propre serveur, s'il exécute Umami 2 ou 3 sur PostgreSQL :

1. Définissez l'ancien secret sur le nouvel Umami, `figala env set APP_SECRET`, afin que les connexions restent valides et que les
   visiteurs déjà vus ne soient pas comptés comme nouveaux. Si l'ancien n'a jamais eu d'`APP_SECRET`, sa valeur est l'ancienne `DATABASE_URL`.
2. Copiez la base de données. `--clean --if-exists` remplace les tables vides que le nouvel Umami a créées :

   ```bash
   pg_dump --no-owner --no-acl --clean --if-exists -f dump.sql "<the old connection string>"
   figala db shell -- -f dump.sql
   ```

3. Redémarrez Umami avec `figala restart`. Au démarrage, il met à niveau les tables d'une version plus ancienne.
4. Modifiez l'adresse du script sur votre site. Avec votre propre domaine sur Pro, vous pouvez conserver l'ancienne adresse et ne déplacer que
   l'enregistrement DNS.

Umami 1 et MySQL nécessitent une étape préalable ; la documentation d'Umami décrit les deux cas. Depuis Umami Cloud, vous pouvez télécharger chaque site web
sous forme de fichiers CSV, mais la documentation d'Umami ne décrit une importation que vers Umami Cloud ; sur votre propre Umami, le comptage repart donc de zéro.

## Quand Figala n'est pas le bon endroit

- **Vous voulez que quelqu'un d'autre mette à jour Umami.** Umami Cloud et PikaPods le font pour vous. Sur Figala, vous changez la version vous-même.
- **Vous cherchez le prix le plus bas et vous avez votre propre stockage de sauvegarde.** PikaPods est moins cher.
- **Aucune entreprise américaine ne doit être impliquée.** Sur Figala, le trafic passe par Cloudflare.

## Questions

### Pourquoi certains visiteurs n'apparaissent-ils pas ?

Les bloqueurs de publicités bloquent `script.js` et `/api/send` sur de nombreuses adresses. Umami peut utiliser d'autres noms : définissez `TRACKER_SCRIPT_NAME` et
`COLLECT_API_ENDPOINT`, déployez, puis modifiez le code de suivi. Une adresse sous votre propre domaine aide également.

### Comment mettre à jour Umami ?

Changez la version dans `image` et déployez. Umami met à jour ses tables au démarrage. Lisez d'abord les notes de la nouvelle version ; si
quelque chose se passe mal, restaurez la base de données à la minute précédant la mise à jour et revenez à la version précédente.

### Un assistant IA peut-il lire mes statistiques ?

Umami dispose d'un serveur MCP officiel, en lecture seule, pour des clients tels que Claude, ChatGPT et Cursor.

### La base de données grossit-elle sans fin ?

Oui, Umami conserve tout jusqu'à ce que vous le supprimiez. `figala db shell` ouvre la base de données si vous voulez supprimer d'anciens événements.
