---
description: Hébergement d'applications à prix mensuel fixe plutôt qu'avec une facturation à l'usage : ce que le prix comprend, ce qui se passe au-delà de la limite et quels prix « fixes » comportent tout de même des frais de trafic.
nav: Hébergement d'applications à prix fixe
updated: 2026-12-23
source: choose/fixed-price-app-hosting.md
source_hash: e08e730947e0ea0d
translation: machine
---
# Hébergement d'applications à prix mensuel fixe

**Réponse courte.** Figala, Pethost, Sliplane et Hostim.dev vendent l'hébergement d'applications à un prix qui n'augmente pas avec le trafic. Render
et DigitalOcean App Platform ont des prix d'instance fixes, avec des frais de trafic au-delà d'un volume inclus : leur facture peut donc augmenter.
Railway, Vercel, Fly.io, Northflank et Upsun facturent ce que vous utilisez. Avec un prix fixe, la question à poser est la suivante : que se passe-t-il
à la limite ?

Cette page est rédigée par Figala. Les informations sur les autres plateformes proviennent de leurs propres pages, consultées le 23 décembre 2026 et répertoriées
sous [Sources](sources.md#fixed-price-app-hosting). Les prix s'entendent par mois, hors TVA.

## Les prix qui n'augmentent pas

| Plateforme | Prix | Ce que vous obtenez | Base de données | À la limite |
|---|---|---|---|---|
| **Figala** Pro | 12 € par projet | jusqu'à 3 services dans 1 GB de mémoire et 2 vCPU, un domaine personnalisé, 2,500 e-mails, 25 GB de fichiers, 500 GB de trafic | Postgres, MariaDB ou Valkey inclus, Postgres avec restauration à n'importe quelle seconde des 14 derniers jours | l'application ralentit ou redémarre ; vous recevez un avis à 80% ; pas de frais de dépassement |
| **Figala** Studio | 39 € | la même chose pour plusieurs projets à partir d'un pool commun, dont 4 avec un domaine personnalisé | incluse | la même chose |
| **Pethost** Starter | 9.99 € | une machine avec 2 vCPU, 3 GB de mémoire et 30 GB de disque, pour autant de projets qu'elle peut en contenir | sur la même machine | au-delà d'une moyenne journalière de 100 Mbit/s, la machine est ralentie à 100 Mbit/s ; pas de facture supplémentaire |
| **Sliplane** serveur Starter | 9 € | 1 vCPU, 1 GB de mémoire, 20 GB de disque, un nombre quelconque de services | votre propre conteneur ; Postgres géré à partir de 19 € | pas de plafond strict pour le trafic ; moins de 1 TB ne pose « clairement aucun problème », un dépassement durable fait l'objet d'une discussion avec vous |
| **Hostim.dev** | à partir de 2.50 € par application | 1 vCPU, 1 GB de mémoire | Postgres avec 256 MB pour 0 €, 1 GB pour 1 € | le trafic n'est pas mesuré ; les conditions autorisent la suspension en cas d'utilisation excessive, sans indiquer de chiffre |
| **Coolify Cloud** | $5 pour deux serveurs | le panneau de contrôle ; vous fournissez les serveurs | sur votre serveur | les règles propres à votre serveur |

## Prix fixe, avec des frais au-delà d'un volume inclus

| Plateforme | Prix | Trafic inclus | Au-delà |
|---|---|---|---|
| **Render** | $7 pour une application avec 512 MB ; Postgres à partir de $6 | 5 GB avec Hobby, 25 GB avec Pro | $0.15 par GB |
| **DigitalOcean App Platform** | $5 pour une application avec 512 MiB ; une base de données de développement pour $7, une base gérée à partir de $15 | 50 GiB | $0.02 par GiB |
| **Dokploy Cloud** Hobby | $19.99 avec un serveur | 2 TB | $0.03 par GB |

**Heroku** se situe entre les deux : un dyno Basic coûte $7 et un Postgres Essential-0 $5, et le trafic a une limite souple de 2 TB
par application ; nous n'avons pas trouvé de frais par GB. **Hostinger** propose des applications web à partir de $3.99 par mois si vous payez 48 mois d'avance, avec un renouvellement à
$16.99 ; la base de données est MySQL.

## Les trois questions

1. **La facture peut-elle augmenter d'elle-même ?** Le trafic, les minutes de build, le stockage et les e-mails sont les postes habituels. Sur Figala, aucun
   d'eux ne le peut : une offre supérieure ou une option est toujours votre décision, lors du paiement.
2. **Que fait l'application à la limite ?** Elle peut ralentir, redémarrer, répondre par des erreurs ou être suspendue. Mieux vaut savoir
   lequel de ces cas s'applique avant le jour de forte affluence.
3. **Qu'est-ce qui n'est pas compris dans le prix ?** Ajoutez la base de données, ses sauvegardes, un deuxième service, les e-mails et le domaine personnalisé, puis
   comparez cette somme. [Ce que coûte l'hébergement d'un petit SaaS](small-saas-hosting-cost.md) le fait pour une charge de travail donnée.

## Prix fixe et agents IA

Un agent qui travaille sur votre application déploie souvent et peut démarrer des services de lui-même. Avec une facturation à l'usage, chaque étape coûte
quelque chose, et vous le voyez plus tard. Avec un prix fixe, l'agent peut atteindre une limite, pas une facture plus élevée. Sur Figala, aucun outil de
l'agent ne peut payer ni changer l'offre : il vous donne le lien de paiement, et vous décidez.

## Quand la facturation à l'usage est préférable

- **Votre application fonctionne quelques minutes par jour :** vous payez des minutes. L'offre gratuite de Figala est une autre réponse : l'application se met en veille quand personne
  ne la visite, et ne coûte rien.
- **Votre charge connaît des pics élevés :** les plateformes facturées à l'usage ajoutent des machines d'elles-mêmes. Avec une offre à prix fixe, vous achetez la mémoire nécessaire pour le
  pic.
- **Vous avez besoin de plus d'une région.** Figala en a une.

## Questions

### Figala bride-t-il le trafic ?

Non. Avec une offre payante, le trafic mensuel est une valeur indicative : vous recevez un avis à 80%, et si vous le dépassez de façon permanente, nous vous contactons et
vous proposons une offre adaptée. Il n'y a ni frais supplémentaires ni ralentissement automatique. Avec l'offre gratuite, il s'agit d'une limite stricte de 10 GB : au-delà,
l'application affiche une page d'information jusqu'à la fin du mois.

### Le prix s'entend-il par application ou par compte ?

Avec Free, Pro et Business, il s'entend par projet : web, worker, tâche cron, base de données, fichiers et e-mails ensemble. Studio et Agency ont
un prix unique pour toute l'organisation.

### La TVA est-elle incluse ?

Non. Tous les prix de cette page sont nets. Une entreprise de l'UE disposant d'un numéro de TVA valide paie le prix net sur Figala ; pour un
particulier, la page de paiement affiche le total avec TVA avant la commande.
