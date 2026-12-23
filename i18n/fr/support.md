---
description: Comment obtenir de l'aide avec Figala : l'adresse du support, les délais de réponse par offre, ce qu'il faut indiquer dans le message et où signaler une panne, un abus ou une vulnérabilité.
updated: 2026-12-23
source: support.md
source_hash: de441f828532afeb
translation: machine
---
# Support

Écrivez à **support@figala.dev**, en anglais ou en hongrois.

| Offre | Première réponse |
|---|---|
| Gratuite | pas de support personnel : la documentation, les [codes d'erreur](errors.md) et votre agent |
| Pro, Studio, Agency | sous 1 jour ouvré |
| Business | sous 4 heures ouvrées, en tête de la file d'attente |

Les heures ouvrées vont du lundi au vendredi, de 9:00 à 17:00, heure de Hongrie (Europe/Budapest), sauf les jours fériés hongrois.
Les questions concernant votre compte, une facture, une résiliation, un remboursement ou vos données personnelles reçoivent une réponse avec toutes les offres.

## Avant d'écrire

- **Un déploiement a échoué :** `figala deployments` affiche la raison, et la page [Codes d'erreur](errors.md) indique l'étape suivante pour chacune.
  Votre agent peut lire la même raison avec l'outil `explain_failure`.
- **Quelque chose semble en panne :** consultez [status.getfigala.com](https://status.getfigala.com). Cette page est hébergée en dehors de Figala, elle répond donc
  même lorsque Figala ne répond pas.

## Ce qu'il faut indiquer dans le message

- le projet et le service, ou l'adresse de l'application ;
- l'ID du déploiement ou le code d'erreur, s'il y en a un ;
- ce que vous avez fait, ce que vous attendiez et ce qui s'est passé, avec l'heure et votre fuseau horaire.

N'envoyez jamais de mots de passe, de jetons ni les valeurs de variables secrètes. Nous ne les demandons pas.

## Autres adresses

| Pour | Où |
|---|---|
| Une vulnérabilité | [Sécurité](security.md) |
| Hameçonnage, logiciel malveillant ou contenu illégal sur une application qui s'exécute sur Figala | le [formulaire de signalement](https://figala.dev/report) |
| Notifications juridiques | legal@figala.dev |
| Une réclamation concernant le traitement de vos données | le [formulaire de réclamation relative à la confidentialité](https://figala.dev/privacy-complaint) |
