---
description: Figala Sites est un WordPress que votre agent d'IA construit et exploite : lancer un site, l'outil WordPress, les extensions, le cache edge, l'e-mail, les sauvegardes et l'annulation, et les limites.
nav: Figala Sites (WordPress)
updated: 2026-11-20
source: sites.md
source_hash: 451f30af383abb59
translation: machine
---
# Figala Sites

Figala Sites est un WordPress que votre agent d'IA construit et exploite pour vous. Vous décrivez le site que vous voulez ; l'agent
installe WordPress, choisit un thème, crée les pages et le menu, ajoute les extensions et assure son fonctionnement, via le serveur
MCP de Figala. Avant chaque modification, il effectue une sauvegarde, et une seule demande suffit pour annuler la modification.

Il s'agit de votre propre installation WordPress, sur l'offre Pro ou dans un pool Studio ou Agency. La mise à jour de WordPress,
des thèmes et des extensions vous incombe ; les versions mineures de WordPress et les mises à jour des extensions et des thèmes
s'installent automatiquement.

## Lancer un site

Demandez à votre agent :

<!-- prompt -->

> Créez un site WordPress sur Figala pour une petite boulangerie à Vienne : une page d'accueil, une page avec la carte et les prix,
> les horaires d'ouverture et un formulaire de contact.

<!-- /prompt -->

Ou lancez-le vous-même :

```bash
figala templates deploy wordpress
```

Ce que vous obtenez, en 85 secondes environ :

- **WordPress** depuis l'image officielle, avec les fichiers téléversés, les thèmes et les extensions sur un volume ;
- **MariaDB**, avec une sauvegarde quotidienne ;
- **un vrai cron** : les tâches planifiées de WordPress s'exécutent toutes les 5 minutes, même sans visiteurs ;
- **l'e-mail** via l'[e-mail applicatif](email.md) : les réinitialisations de mot de passe et les messages des formulaires partent de votre domaine ;
- **le cache edge** pour les visiteurs qui ne sont pas connectés (voir ci-dessous) ;
- **privé jusqu'à la configuration** : tant que l'installateur n'a pas été exécuté, seuls les membres de votre organisation peuvent ouvrir l'adresse.
  Rendez-le ensuite public avec `figala protection off` (ou demandez-le à l'agent).

## L'outil WordPress

L'agent travaille avec WP-CLI, la ligne de commande officielle de WordPress, via un unique outil MCP, `wordpress`, ou via la CLI :

```bash
figala wp -- plugin install contact-form-7 --activate
figala wp -- post create --post_type=page --post_title=Menu --post_status=publish
figala wp -- option update blogname "Bäckerei Hofer"
```

Chaque appel s'exécute dans une tâche ponctuelle avec les fichiers et la base de données du site, sous l'utilisateur du serveur web.
Toutes les commandes WP-CLI fonctionnent, y compris celles propres aux extensions, sauf celles qui pourraient exécuter du code
arbitraire ou lire des secrets : `eval`, `eval-file`, `shell`, `db`, `config`, `cli`, `package`, `server`, ainsi que `--exec`
et `--require`. Les hachages de mots de passe et les jetons de session ne sont pas affichés.

Les **extensions** provenant de wordpress.org sont d'abord vérifiées dans le répertoire des extensions : une extension fermée ou
inconnue n'est pas installée, et une extension sans mise à jour depuis deux ans déclenche un avertissement. Une extension provenant
d'une URL ou d'un fichier ZIP nécessite votre confirmation (`--yes` dans la CLI).

## Sauvegardes et annulation

Avant chaque commande qui modifie le site, l'outil le sauvegarde (les tables de la base de données, les extensions et les thèmes ;
les dix dernières sauvegardes sont conservées). En cas de problème :

```bash
figala wp -- figala backups                 # the backups, newest first
figala wp --yes -- figala restore --last    # back to the state before the last change
```

Une restauration sauvegarde d'abord l'état actuel, elle peut donc elle aussi être annulée. L'agent vous consulte avant de restaurer.
Les fichiers téléversés se trouvent sur le volume et ne font pas partie de ces sauvegardes ; le volume dispose de sa propre sauvegarde horaire.

## Le cache edge

Les pages destinées aux visiteurs non connectés sont mises en cache sur l'edge de Cloudflare, au plus près du visiteur :

| Mesuré le 2026-11-19 | Depuis l'edge | Depuis le serveur |
|---|---|---|
| Page d'accueil | 72-112 ms | 252 ms |
| Un article | 23-25 ms | 126-135 ms |

Les utilisateurs connectés, l'administration, le panier et la page de paiement sont toujours servis par le serveur. Lorsqu'un article,
une page ou un menu est enregistré, les pages du site sont purgées de l'edge ; la nouvelle version est apparue en moins de 4 secondes.
Sur votre propre domaine, le cache fonctionne de la même manière. Les tentatives répétées sur `wp-login.php` et `xmlrpc.php` sont
ralenties au niveau de l'edge.

## Paramètres de sécurité par défaut

- XML-RPC est désactivé, ainsi que l'éditeur de fichiers de l'administration.
- WP-CLI, les sauvegardes et l'extension Figala se trouvent dans `wp-content/figala`, que le serveur web ne sert pas.
- Les mises à jour des extensions et des thèmes s'installent automatiquement.

## Limites

- Une page qui n'est pas en cache (utilisateurs connectés, panier d'une boutique) est générée par WordPress lui-même, avec 512 Mo de
  mémoire et 10 workers du serveur web : 126-257 ms pour un petit site, davantage avec des extensions lourdes. Dans nos mesures, un
  cache d'objets a ralenti un petit site (147 → 194 ms) ; il n'est donc pas configuré.
- Une requête peut durer au maximum 125 secondes et un téléversement peser au maximum 100 Mo.
- Il n'est pas encore possible de tester d'abord une modification importante sur une copie du site ; la sauvegarde effectuée avant
  chaque modification sert de filet de sécurité.
