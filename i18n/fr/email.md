---
description: E-mails transactionnels envoyés par votre application sur Figala : activation, variables SMTP, votre domaine d'envoi avec trois CNAME et DMARC, limites mensuelles, rebonds et journal.
nav: E-mail applicatif
updated: 2026-12-24
source: email.md
source_hash: fed3fb6da50cbfce
translation: machine
---
# E-mail applicatif

Votre application peut envoyer des e-mails transactionnels (confirmations d'inscription, réinitialisations de mot de passe, reçus, notifications) depuis votre propre
domaine via SMTP. Figala prend en charge le message, le conserve jusqu'à sa remise et enregistre les rebonds et les plaintes. Il n'y a
ni boîtes aux lettres, ni redirection, ni newsletters : l'e-mail applicatif est destiné aux messages qu'une personne reçoit parce qu'elle a fait
quelque chose dans votre application.

## Activer l'e-mail applicatif

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Ou `figala mail enable` et `figala mail domains add example.com` ; avec MCP : `mail_setup`. Chaque service du projet
reçoit alors ses propres identifiants SMTP au moyen de ces variables :

| Variable | Valeur |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS dès le premier octet) |
| `SMTP_USER`, `SMTP_PASSWORD` | les identifiants du service |
| `SMTP_FROM` | `noreply@<your domain>` dès qu'un domaine d'envoi est actif ; avant cela, l'adresse partagée, `<name>@apps.figala.app` |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Référencez-les dans `figala.toml` sous la forme `${{mail.SMTP_URL}}`. Les identifiants ne fonctionnent que depuis l'environnement
de ce service ; une application située ailleurs ne peut pas les utiliser.

## Votre domaine d'envoi

L'expéditeur (`From`, ainsi que l'enveloppe) doit appartenir à un domaine d'envoi du projet, ou à un sous-domaine de celui-ci. Ajoutez la racine
(`example.com`) ; Figala fournit trois enregistrements `CNAME`, ainsi qu'un enregistrement `DMARC` si le domaine n'en a pas :

| Type | Nom | Pointe vers |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | un nom sous `dk.figala.app` (indiqué dans la sortie) |
| `CNAME` | `ahasend2._domainkey.example.com` | un nom sous `dk.figala.app` (indiqué dans la sortie) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (les rebonds reviennent ici) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, uniquement si vous n'avez pas encore de DMARC (libre à vous de le durcir) |

La sortie nomme votre fournisseur DNS, renvoie vers sa page DNS et donne les noms des enregistrements sous la forme demandée par cette page
([Domaines personnalisés](domains.md) donne plus de détails). Chez Cloudflare, laissez ces enregistrements `CNAME` en mode DNS uniquement (nuage gris).

Votre messagerie existante (MX, SPF de votre fournisseur de messagerie) ne change pas. `figala mail domains status example.com` (ou
`mail_dns_status`) affiche chaque enregistrement avec la réponse actuelle du DNS.

## Avant que votre domaine soit actif

L'application envoie depuis l'adresse partagée `<name>@apps.figala.app`, où `<name>` est l'adresse figala.app du projet, à n'importe quel
destinataire. Les réponses parviennent au propriétaire du projet, sauf si l'application définit son propre `Reply-To`. Les règles de cette adresse sont les mêmes
pour toutes les offres :

- au maximum **50 messages par jour et 200 par mois** par projet ;
- une plainte pour spam ou trois rebonds en 30 jours la ferment pour le projet, car toutes les applications qui utilisent l'adresse partagent sa
  réputation. Avec une offre payante, votre propre domaine continue d'envoyer ; avec l'offre gratuite, l'envoi s'arrête jusqu'à ce que nous ayons examiné la situation.

Avec l'offre gratuite, c'est le seul expéditeur : un domaine d'envoi qui vous est propre nécessite une offre payante. Avec une offre payante, une fois votre domaine
actif, **déployez à nouveau** : le déploiement place la nouvelle adresse dans `SMTP_FROM`. D'ici là, l'application en cours d'exécution peut continuer à envoyer
depuis l'adresse partagée.

## Limites

- **Par mois**, selon l'offre : gratuite 200 (au maximum 50 par jour), Pro 2,500, Business 5,000, Studio 5,000, Agency 15,000
  messages ; davantage par packs de 10,000 (pas avec l'offre gratuite). À 80 %, vous recevez un avis ; à 100 %, le serveur refuse les nouveaux messages (`550 [mail.quota]`) jusqu'au mois
  suivant ou jusqu'à l'ajout d'un pack. Depuis l'adresse partagée, au maximum 200 d'entre eux.
- **Pendant les 14 premiers jours d'un nouveau projet** : au maximum 100 messages par jour avec une offre payante (l'offre gratuite reste à 50 par jour). Ensuite,
  il n'y a plus de limite quotidienne : c'est la limite mensuelle qui compte, et au maximum un quart de celle-ci part en une heure (`451` au-delà).
- **Un destinataire par message**, 10 MB au maximum.
- **L'envoi en masse est refusé.** Si le même message est envoyé à de nombreuses adresses différentes en l'espace d'une heure (20 pour un nouveau
  projet), l'envoi s'arrête pour le projet : c'est à cela que ressemble un formulaire de contact détourné.
- Un refus temporaire est signalé par `451` : réessayez plus tard, comme les clients SMTP le font d'eux-mêmes.

## Rebonds, plaintes et journal

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Un rebond définitif ou une plainte pour spam place l'adresse sur la liste de suppression du projet : les messages qui lui sont destinés sont refusés avec
`550`, ce qui préserve votre réputation d'expéditeur. Si l'adresse fonctionne à nouveau, retirez-la avec
`figala mail suppressions remove <address>`. Avec MCP : `mail_log`, `mail_suppressions`.

## SMTP sortant vers d'autres fournisseurs

Les serveurs n'autorisent pas les connexions sortantes vers Internet sur les ports 25, 465 et 587. Pour envoyer par l'intermédiaire d'un autre
fournisseur (un service de newsletter, par exemple), utilisez son API HTTP.
