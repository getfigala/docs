---
description: Connecter votre propre domaine à une application Figala : les enregistrements DNS, leur configuration chez votre fournisseur DNS, le domaine racine (apex), le transfert d'un domaine en ligne sans interruption et les étapes par fournisseur DNS (Cloudflare, INWX, Rackhost et autres).
nav: Domaines personnalisés
updated: 2026-12-24
source: domains.md
source_hash: e3be45c21f4fcc17
translation: machine
---
# Domaines personnalisés

Chaque application a une adresse sous `figala.app`. Pour la servir sur votre propre domaine, ajoutez le domaine et définissez deux enregistrements chez votre
fournisseur DNS. Figala émet le certificat et le renouvelle ; vous gérez vous-même votre zone DNS, nous vous indiquons seulement ce qu'il faut
définir.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

La sortie nomme votre fournisseur DNS et contient un lien vers sa page DNS. Avec MCP : `add_domain`, puis `domain_status`. Dans `figala.toml` : `domains = ["www.example.com"]` sur le service.

## Les enregistrements

| Type | Nom | Valeur | Raison |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (indiquée dans la sortie) | prouve que le domaine vous appartient |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (la cible du projet, indiquée dans la sortie) | envoie le trafic vers Figala |

Figala vérifie les enregistrements chaque minute avec trois résolveurs publics, puis moins souvent. Lorsque les deux sont corrects, le
certificat est émis et le domaine est mis en ligne ; avec un fournisseur DNS qui publie rapidement, il a fallu 3 minutes entre le
CNAME et HTTPS (2026-11-06). Si quelque chose ne va pas, `figala domains status` indique quel enregistrement est en cause et ce que le DNS affiche
à la place.

- Supprimez tout ancien enregistrement `A` ou `AAAA` portant le même nom. Un enregistrement `CAA` doit autoriser l'une des autorités `letsencrypt.org`,
  `pki.goog`, `ssl.com` ou `digicert.com` ; sinon, aucun certificat ne peut être émis, et le statut l'indique.
- Un enregistrement TXT `_acme-challenge` laissé par un hébergeur précédent peut bloquer le certificat ; supprimez-le.
- Les enregistrements de messagerie (MX, SPF, DKIM, DMARC) ne sont pas modifiés.

## Définir les enregistrements chez votre fournisseur

Figala recherche les serveurs de noms du domaine et reconnaît 35 fournisseurs DNS à partir de ceux-ci. La page du domaine dans le panneau,
`figala domains add` et `add_domain` donnent alors :

- le nom du fournisseur et un lien vers la page où ses clients modifient les enregistrements DNS ;
- les noms des enregistrements tels que les éditeurs DNS les demandent, sans le domaine (`www` et `_figala.www` ; `@` désigne le domaine
  lui-même) ;
- les particularités de ce fournisseur, par exemple la nécessité d'un point à la fin de la valeur d'un `CNAME`.

### En un clic

[Domain Connect](https://www.domainconnect.org/) est un standard ouvert pris en charge par Cloudflare, GoDaddy, IONOS, Vercel et d'autres
fournisseurs. Lorsque le fournisseur a approuvé le modèle de Figala, un bouton vous mène à la page du fournisseur lui-même. Vous vous y
connectez, vous consultez les enregistrements et vous les approuvez. Figala ne voit jamais votre mot de passe, n'obtient aucun accès à votre zone DNS et ne
peut rien y modifier par la suite. Le lien est signé, et le fournisseur vérifie la signature avec la clé publique qui figure dans
le DNS de Figala.

> [!NOTE]
> Les modèles de Figala sont prêts mais ne sont encore actifs chez aucun fournisseur (24 décembre 2026) : chaque fournisseur les examine d'abord.
> Tant qu'un fournisseur ne les a pas, le lien vers sa page DNS et les enregistrements s'affichent à la place. Figala interroge le fournisseur à chaque fois,
> de sorte que le bouton apparaît de lui-même dès que le modèle y est actif.

La configuration en un clic est réservée aux sous-domaines, `www` compris. Le domaine racine (apex) et un transfert avec `--migration` nécessitent les étapes ci-dessous.

## Le domaine racine (apex) (example.com)

La racine d'une zone ne peut pas avoir de CNAME ; le domaine racine (apex) dépend donc de ce que propose votre fournisseur DNS. Figala reconnaît le
fournisseur à partir des serveurs de noms et donne les enregistrements correspondants.

| Votre fournisseur DNS | Enregistrements |
|---|---|
| propose ALIAS ou l'aplatissement de CNAME (CNAME flattening) (Cloudflare, INWX, Namecheap, Gandi) | un `ALIAS` (ou un `CNAME` aplati) vers la même cible, le TXT `_figala` et un TXT supplémentaire donné par la sortie |
| ne les propose pas | deux enregistrements `A` vers les adresses edge de Figala : le mode `redirect` redirige `example.com` vers `www.example.com`, le mode `serve` y sert l'application |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Les modes avec enregistrements `A` ne sont pas encore disponibles. D'ici là, utilisez `www.example.com` comme adresse principale, ou transférez le
> DNS du domaine vers un fournisseur qui propose ALIAS (un compte Cloudflare gratuit convient) ; les enregistrements de messagerie restent tels quels.

## Transférer un domaine en ligne sans interruption

Si le domaine sert actuellement un site ailleurs, ajoutez-le avec `--migration`. Figala donne d'abord les enregistrements TXT et émet le
certificat avant que vous ne basculiez ; vous modifiez le CNAME (ou l'ALIAS) en dernier, et le nouvel hébergeur répond avec un certificat valide
dès la première requête.

```bash
figala domains add www.example.com --migration
```

## Par fournisseur DNS

### Cloudflare

- Le `CNAME` peut passer par le proxy (nuage orange). Votre propre zone Cloudflare se trouve alors devant l'edge de Figala, et certains
  paramètres de votre zone (cache, règles) s'appliquent avant les nôtres.
- Le domaine racine (apex) fonctionne avec l'aplatissement de CNAME : ajoutez `example.com` en tant que `CNAME`.
- Mesuré le 2026-11-06 (un seul compte) : en ligne avec HTTPS en 150 secondes.

### INWX

- Le domaine racine (apex) utilise un enregistrement `ALIAS`, avec l'enregistrement TXT supplémentaire indiqué dans la sortie ; sans ce TXT, le
  domaine n'a pas été mis en ligne, avec lui il l'a été en moins de 2 minutes (2026-11-06).
- Les enregistrements MX et SPF du domaine racine (apex) restent à côté de l'ALIAS.
- La « redirection d'URL » d'INWX ne répond qu'en `http` : `https://example.com` ne s'ouvrirait pas, Figala ne l'utilise donc pas.

### Rackhost

- Serveurs de noms `ns1-4.dns24.hu`. Ajoutez le `CNAME` et le `TXT` d'un sous-domaine dans l'éditeur DNS ; mesuré le
  2026-11-06 : en ligne avec HTTPS en 373 secondes.
- Le domaine racine (apex) : Rackhost ne propose pas ALIAS ; utilisez donc `www`, ou transférez le DNS (voir la note ci-dessus).

### Autres fournisseurs

Le `CNAME` et le `TXT` fonctionnent avec tous les fournisseurs. La plupart des éditeurs demandent le nom sans le domaine (`www` et
`_figala.www`), et la sortie le donne sous cette forme ; `figala domains status` affiche ce que répond le DNS, ce qui vous permet de voir si
l'enregistrement a été créé sous le bon nom.

## Limites

- Les domaines personnalisés sont inclus dans les offres payantes : Pro 1 (davantage avec l'option +1 domaine), Business 5 ; l'offre gratuite n'en comprend aucun,
  son application se trouve à l'adresse `<name>.figala.app`. Un domaine, son `www` et ses autres sous-domaines comptent pour un seul.
- Un domaine appartient à un seul projet. Après sa suppression, il est réservé pendant 30 jours à votre organisation, afin que personne d'autre ne puisse
  le revendiquer entre-temps.
- Il n'est pas possible d'ajouter un domaine lors d'un déploiement effectué avant de se connecter : récupérez d'abord l'application ([Déployer avant de se connecter](claim.md)).
