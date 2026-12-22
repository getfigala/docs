---
description: E-mails transactionnels de votre application sur Figala : l'activation, les variables SMTP, votre domaine d'envoi avec trois CNAME et DMARC, les limites mensuelles, les rebonds et le journal.
nav: E-mail applicatif
updated: 2026-12-05
source: email.md
source_hash: 523119124e08dc2e
translation: machine
---
# E-mail applicatif

Votre application peut envoyer des e-mails transactionnels (confirmations d'inscription, réinitialisations de mot de passe, reçus, notifications) depuis
votre propre domaine via SMTP. Figala accepte le message, le conserve jusqu'à sa remise et enregistre les rebonds et les plaintes. Il
n'y a ni boîtes aux lettres, ni redirection, ni newsletters : l'e-mail applicatif sert aux messages qu'une personne reçoit parce qu'elle a
fait quelque chose dans votre application.

## Activation

```toml
[mail]
smtp = true
domains = ["example.com"]
```

Ou `figala mail enable` et `figala mail domains add example.com` ; avec MCP : `mail_setup`. Chaque service du projet
reçoit alors ses propres identifiants SMTP via ces variables :

| Variable | Valeur |
|---|---|
| `SMTP_URL` | `smtps://<user>:<password>@smtp.figala.app:465` |
| `SMTP_HOST`, `SMTP_PORT` | `smtp.figala.app`, `465` (TLS dès le premier octet) |
| `SMTP_USER`, `SMTP_PASSWORD` | les identifiants du service |
| `SMTP_FROM` | `noreply@<your domain>` dès qu'un domaine d'envoi est actif ; avant cela, sur l'offre gratuite `<name>@apps.figala.app`, sur une offre payante l'expéditeur de test |

```js
import nodemailer from "nodemailer";
const mail = nodemailer.createTransport(process.env.SMTP_URL);
await mail.sendMail({ from: process.env.SMTP_FROM, to: user.email, subject: "Your sign-in link", text });
```

Référencez-les dans `figala.toml` sous la forme `${{mail.SMTP_URL}}`. Les identifiants ne fonctionnent que depuis
l'environnement propre à ce service ; une application hébergée ailleurs ne peut pas les utiliser.

## Votre domaine d'envoi

L'expéditeur (`From`, ainsi que l'enveloppe) doit appartenir à un domaine d'envoi du projet ou à l'un de ses sous-domaines. Ajoutez la racine
(`example.com`) ; Figala fournit trois enregistrements `CNAME`, ainsi qu'un enregistrement `DMARC` si le domaine n'en a pas :

| Type | Nom | Pointe vers |
|---|---|---|
| `CNAME` | `ahasend._domainkey.example.com` | un nom sous `dk.figala.app` (indiqué dans la sortie) |
| `CNAME` | `ahasend2._domainkey.example.com` | un nom sous `dk.figala.app` (indiqué dans la sortie) |
| `CNAME` | `fgl.example.com` | `mail.figala.app` (les rebonds reviennent ici) |
| `TXT` | `_dmarc.example.com` | `v=DMARC1; p=none`, uniquement si vous n'avez pas encore de DMARC (le durcir relève de votre choix) |

Votre messagerie existante (MX, SPF de votre fournisseur de boîte aux lettres) ne change pas. `figala mail domains status example.com` (ou
`mail_dns_status`) affiche chaque enregistrement avec ce que le DNS répond actuellement.

Tant qu'aucun domaine n'est actif :

- **Sur l'offre gratuite**, il n'y a pas de domaine d'envoi qui vous soit propre (un domaine personnalisé nécessite une offre payante). L'application envoie depuis
  `<name>@apps.figala.app`, où `<name>` est l'adresse figala.app du projet, vers n'importe quel destinataire. Les réponses vont au
  propriétaire du projet, sauf si l'application définit son propre `Reply-To`.
- **Sur une offre payante**, l'application peut envoyer des messages de test depuis `<project>@sandbox.figala.dev`, uniquement vers les adresses vérifiées
  de l'équipe du projet (50 par jour et par projet).

## Limites

- **Par mois**, selon l'offre : gratuite 200 (au plus 50 par jour), Pro 2 500, Business 5 000, Studio 5 000, Agency 10 000
  messages ; davantage par packs de 10 000 (pas sur l'offre gratuite). À 80 % vous recevez un avis ; à 100 % le serveur refuse les nouveaux messages (`550 [mail.quota]`) jusqu'au
  mois suivant ou jusqu'à l'achat d'un pack.
- **Pendant les 14 premiers jours d'un nouveau projet** : au plus 100 messages par jour sur une offre payante (l'offre gratuite reste à 50 par jour).
- **Un destinataire par message**, 10 MB au maximum.
- **L'envoi en masse est refusé.** Si le même message part vers de nombreuses adresses différentes en moins d'une heure (20 pour un nouveau
  projet), l'envoi est stoppé pour le projet : c'est le comportement typique d'un formulaire de contact détourné.
- Un refus temporaire est un `451` : réessayez plus tard, comme le font d'eux-mêmes les clients SMTP.

## Rebonds, plaintes et journal

```bash
figala mail log --recipient anna@example.org   # what happened to each message
figala mail stats --days 7
figala mail suppressions                       # addresses that bounced or complained
```

Un rebond définitif ou une plainte pour spam place l'adresse sur la liste de suppression du projet : les messages vers cette adresse sont refusés avec
`550`, de sorte que votre réputation d'expéditeur reste intacte. Si l'adresse fonctionne de nouveau, retirez-la avec
`figala mail suppressions remove <address>`. Avec MCP : `mail_log`, `mail_suppressions`.

## SMTP sortant vers d'autres fournisseurs

Les serveurs n'autorisent pas les connexions sortantes vers Internet sur les ports 25, 465 et 587. Pour envoyer via un autre
fournisseur (un service de newsletter, par exemple), utilisez son API HTTP.
