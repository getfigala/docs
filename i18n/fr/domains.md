---
description: Connectez votre propre domaine à une application Figala : les enregistrements DNS, le domaine racine (apex), la migration d'un domaine en ligne sans interruption, et les étapes par fournisseur DNS (Cloudflare, INWX, Rackhost et autres).
nav: Domaines personnalisés
updated: 2026-11-20
source: domains.md
source_hash: 27457ad34af0ae10
translation: machine
---
# Domaines personnalisés

Chaque application a une adresse sous `figala.app`. Pour la servir sur votre propre domaine, ajoutez le domaine et définissez deux enregistrements chez votre
fournisseur DNS. Figala émet le certificat et le renouvelle ; vous gérez vous-même votre zone DNS, nous nous contentons de vous indiquer ce qu'il faut
configurer.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

Avec MCP : `add_domain`, puis `domain_status`. Dans `figala.toml` : `domains = ["www.example.com"]` sur le service.

## Les enregistrements

| Type | Nom | Valeur | Rôle |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (indiqué dans la sortie) | prouve que le domaine vous appartient |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (la cible du projet, indiquée dans la sortie) | envoie le trafic vers Figala |

Figala vérifie les enregistrements chaque minute auprès de trois résolveurs publics, puis moins souvent. Lorsque les deux sont corrects, le
certificat est émis et le domaine passe en ligne ; avec un fournisseur DNS qui publie rapidement, il a fallu 3 minutes entre la création du
CNAME et le HTTPS (2026-11-06). En cas de problème, `figala domains status` indique quel enregistrement est en cause et ce que le DNS affiche à la place.

- Supprimez tout ancien enregistrement `A` ou `AAAA` sur le même nom. Un enregistrement `CAA` doit autoriser `letsencrypt.org`,
  `pki.goog`, `ssl.com` ou `digicert.com` ; sinon aucun certificat ne peut être émis, et le statut l'indique.
- Un enregistrement TXT `_acme-challenge` laissé par un hébergeur précédent peut bloquer le certificat ; supprimez-le.
- Les enregistrements de messagerie (MX, SPF, DKIM, DMARC) ne sont pas modifiés.

## Le domaine racine (apex, example.com)

La racine d'une zone ne peut pas avoir de CNAME ; le domaine racine dépend donc de ce que propose votre fournisseur DNS. Figala reconnaît le
fournisseur à partir des serveurs de noms et fournit les enregistrements correspondants.

| Votre fournisseur DNS | Enregistrements |
|---|---|
| propose ALIAS ou l'aplatissement de CNAME (Cloudflare, INWX, Namecheap, Gandi) | un `ALIAS` (ou un `CNAME` aplati) vers la même cible, le TXT `_figala`, et un TXT supplémentaire indiqué dans la sortie |
| ne le propose pas | deux enregistrements `A` vers les adresses de l'edge de Figala : le mode `redirect` redirige `example.com` vers `www.example.com`, le mode `serve` y sert l'application |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Les modes à enregistrements `A` ne sont pas encore disponibles. D'ici là, utilisez `www.example.com` comme adresse principale, ou transférez
> le DNS du domaine vers un fournisseur qui propose ALIAS (un compte Cloudflare gratuit convient) ; les enregistrements de messagerie restent tels quels.

## Migrer un domaine en ligne sans interruption

Si le domaine sert actuellement un site ailleurs, ajoutez-le avec `--migration`. Figala fournit d'abord les enregistrements TXT et émet le
certificat avant la bascule ; vous modifiez le CNAME (ou l'ALIAS) en dernier, et le nouvel hébergeur répond avec un certificat valide
dès la première requête.

```bash
figala domains add www.example.com --migration
```

## Par fournisseur DNS

### Cloudflare

- Le `CNAME` peut être proxifié (nuage orange). Votre propre zone Cloudflare se place alors devant l'edge de Figala, et certains
  paramètres de votre zone (cache, règles) s'appliquent avant les nôtres.
- Le domaine racine fonctionne avec l'aplatissement de CNAME : ajoutez `example.com` comme `CNAME`.
- Mesuré le 2026-11-06 (un compte) : en ligne avec HTTPS en 150 secondes.

### INWX

- Le domaine racine utilise un enregistrement `ALIAS`, accompagné de l'enregistrement TXT supplémentaire indiqué dans la sortie ; sans ce TXT, le
  domaine n'est pas passé en ligne, avec lui en moins de 2 minutes (2026-11-06).
- Les enregistrements MX et SPF sur la racine restent en place à côté de l'ALIAS.
- La « redirection d'URL » d'INWX ne répond qu'en `http` : `https://example.com` ne s'ouvrirait pas, c'est pourquoi Figala ne l'utilise pas.

### Rackhost

- Serveurs de noms `ns1-4.dns24.hu`. Ajoutez le `CNAME` et le `TXT` d'un sous-domaine dans l'éditeur DNS ; mesuré le
  2026-11-06 : en ligne avec HTTPS en 373 secondes.
- Le domaine racine : Rackhost ne propose pas d'ALIAS ; utilisez donc `www`, ou transférez le DNS (voir la note ci-dessus).

### Autres fournisseurs

Le `CNAME` et le `TXT` fonctionnent avec tous les fournisseurs. Certains éditeurs attendent le nom sans le domaine (`www` et
`_figala.www`) ; `figala domains status` affiche ce que répond le DNS, ce qui vous permet de vérifier que l'enregistrement a été créé sur le bon
nom.

## Limites

- Les domaines personnalisés sont inclus dans les offres payantes : Pro 1 (davantage avec l'option +1 domaine), Business 5 ; l'offre gratuite n'en inclut aucun,
  son application se trouve à l'adresse `<name>.figala.app`. Un domaine, avec son `www` et ses autres sous-domaines, compte pour un seul.
- Un domaine appartient à un seul projet. Après sa suppression, il reste réservé 30 jours à votre organisation, afin que personne d'autre ne puisse
  se l'approprier entre-temps.
- Il n'est pas possible d'ajouter un domaine lors d'un déploiement effectué avant de se connecter : récupérez d'abord l'application ([Déployer avant de se connecter](claim.md)).
