---
description: Quelles plateformes d'hébergement d'applications peuvent envoyer les e-mails de votre application (liens de connexion, reçus), à quel prix, et lesquelles bloquent les ports SMTP 25, 465 et 587.
nav: Hébergement qui envoie des e-mails
updated: 2026-12-23
source: choose/app-hosting-with-email.md
source_hash: 13ae849d9fe97449
translation: machine
---
# Hébergement d'applications capable d'envoyer des e-mails

**Réponse courte.** La plupart des plateformes d'applications n'envoient pas d'e-mails, et plusieurs bloquent les ports SMTP : votre application a donc besoin d'un second fournisseur avec
une API HTTP. L'envoi d'e-mails depuis l'application fait partie de l'offre chez Figala et Upsun. Nodion et Scaleway ont leur propre service avec un prix par
message, Cloudflare inclut 3,000 messages dans Workers Paid, Heroku et Clever Cloud le proposent sous forme d'option.

Cette page est rédigée par Figala. Les informations sur les autres plateformes proviennent de leurs propres pages, consultées le 23 décembre 2026 et répertoriées
sous [Sources](sources.md#hosting-that-sends-email). Elle porte sur les e-mails **transactionnels** : un lien de connexion, un reçu, une notification. Les newsletters nécessitent un
service de newsletter sur toutes les plateformes.

## L'e-mail est-il inclus dans l'offre ?

| Plateforme | E-mails depuis l'application | Prix |
|---|---|---|
| **Figala** | dans toutes les offres, via SMTP, depuis votre propre domaine avec les offres payantes | 200 messages par mois avec Free, 2,500 avec Pro, 5,000 avec Business |
| **Upsun** | dans l'offre, un relais via SendGrid ; aucune garantie de livraison | inclus |
| **Nodion** | son propre relais SMTP | 0.00025 € par message livré |
| **Scaleway** | son propre service, un produit distinct | 300 messages gratuits, puis 0.25 € par tranche de 1,000 |
| **Cloudflare** | son propre service avec Workers Paid, via une API ou SMTP | 3,000 par mois inclus, puis $0.35 par tranche de 1,000 |
| **Clever Cloud** | une option (MailPace) | selon la taille de l'option |
| **Heroku** | des options d'autres entreprises | fixé par chaque entreprise |
| **Scalingo**, **Hostim.dev** | non, ces plateformes l'indiquent elles-mêmes | |
| **Pethost** | non inclus ; la plateforme indique les ports qui fonctionnent avec un autre fournisseur | |

Pour Render, Railway, Vercel, Fly.io, Sliplane, Northflank et Zerops, nous n'avons trouvé aucun service d'e-mail propre à la plateforme dans leur
documentation.

## Quelles plateformes bloquent SMTP

Si votre framework envoie via SMTP, vérifiez d'abord ce point : l'application fonctionne sur votre ordinateur, et sur le serveur la connexion
expire.

| Plateforme | Port 25 | Port 465 | Port 587 |
|---|---|---|---|
| **Figala** | fermé | fermé vers les autres serveurs, ouvert vers son propre `smtp.figala.app` | fermé |
| **DigitalOcean App Platform** | fermé | fermé | fermé |
| **Pethost** | fermé | fermé | fermé ; 2525 et 2587 fonctionnent |
| **Railway** avec Free, Trial et Hobby | fermé | fermé | fermé ; ouvert à partir de Pro |
| **Render** avec les services web gratuits | fermé | fermé | fermé ; avec les services payants, seul le port 25 est fermé |
| **Scaleway** Serverless Containers | fermé | fermé | absent de la liste des ports fermés |
| **Zerops** | fermé | fermé | ouvert |
| **Vercel**, **Upsun** | fermé | ouvert | ouvert |
| **Scalingo**, **Koyeb** | fermé | non documenté | le port recommandé |
| **Heroku** | fermé sur le Common Runtime | non documenté | non documenté |

Pour Clever Cloud, Sliplane, Northflank, Nodion, Hostim.dev et Fly.io, nous n'avons trouvé aucune liste de ports fermés.

Les plateformes ferment ces ports parce qu'une seule application piratée qui envoie du spam ruine la réputation de l'adresse de tous ceux qui partagent le même serveur.

## Envoyer des e-mails depuis votre application sur Figala

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Après le déploiement suivant, chaque service dispose de `SMTP_URL`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` et
`SMTP_FROM`. Toute bibliothèque qui prend en charge SMTP fonctionne avec ces variables :

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Pour votre propre domaine, ajoutez trois enregistrements `CNAME` ; Figala signe les messages avec DKIM et gère les retours en erreur (bounces). Votre boîte aux lettres chez Google
ou Microsoft ne change pas. Tant que le domaine n'est pas actif, l'offre gratuite envoie depuis une adresse sous `apps.figala.app`, et une offre
payante envoie des messages de test à votre équipe. Tout le reste se trouve sur la page [E-mail applicatif](../email.md).

Votre agent peut aussi s'en charger :

<!-- prompt -->

> Active l'e-mail pour cette application sur Figala, envoie la réinitialisation du mot de passe depuis example.com et indique-moi quels enregistrements DNS ajouter.

<!-- /prompt -->

## Quand un fournisseur d'e-mail distinct est préférable

- **Plus d'environ 15,000 messages par mois,** ou une adresse IP dédiée.
- **Newsletters et marketing.** Figala refuse les envois en masse : si un même message est adressé à de nombreuses adresses, l'envoi s'arrête.
- **Réception d'e-mails.** Figala ne reçoit pas de messages pour votre application.
- **Vos autres applications envoient déjà via le même fournisseur.** Utilisez son API HTTP sur Figala ; elle passe par le port 443, qui est
  ouvert.

## Questions

### Ai-je besoin de SPF, DKIM et DMARC ?

Oui, sur toutes les plateformes. Sans eux, le message arrive dans le dossier de spam. Sur Figala, les trois enregistrements `CNAME` contiennent SPF et
DKIM, et nous affichons un enregistrement DMARC si votre domaine n'en a pas.

### Que se passe-t-il au-delà de la limite mensuelle ?

Sur Figala, vous recevez un avertissement à 80%. À 100%, le serveur refuse les nouveaux messages avec une erreur claire jusqu'au mois suivant ou jusqu'à ce que vous achetiez un
pack de 10,000. Il n'y a aucune facturation automatique.

### Puis-je voir si un message est arrivé ?

`figala mail log --recipient anna@example.org` indique ce qu'il est advenu de chaque message. Une adresse qui a renvoyé une erreur est ajoutée à une
liste de suppression, afin que votre domaine conserve sa réputation.
