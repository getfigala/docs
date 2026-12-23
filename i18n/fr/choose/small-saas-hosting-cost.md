---
description: Un petit SaaS (web, worker, tâche cron horaire, Postgres avec restauration à un instant précis, fichiers, 2,000 e-mails) chiffré sur sept plateformes d'hébergement, poste par poste, ainsi que les offres Postgres les moins chères avec restauration à un instant précis.
nav: Ce que coûte un petit SaaS
updated: 2026-12-23
source: choose/small-saas-hosting-cost.md
source_hash: 85f8589b0116605b
translation: machine
---
# Ce que coûte l'hébergement d'un petit SaaS

**Réponse courte.** Pour un service web, un worker, une tâche cron horaire, Postgres avec restauration à un instant précis, quelques fichiers et 2,000
e-mails par mois, nous comptons 12 € sur Figala Pro, 15 € sur votre propre serveur avec Coolify, 20 à 31 € sur Railway, 43 € sur Fly.io, 48 €
sur Render, 60 € sur Heroku et 75 à 143 € sur Vercel avec Neon. La base de données avec restauration est généralement le poste le plus important. L'e-mail est
inclus chez Figala et en supplément chez les autres.

Cette page est rédigée par Figala. Le calcul utilise les listes de prix publiques des fournisseurs, consultées le 22 décembre 2026 et répertoriées
sous [Sources](sources.md#what-a-small-saas-costs). Nous les consultons à nouveau chaque mois.

## La charge de travail

| Élément | Taille |
|---|---|
| Service web, toujours actif | 0.5 vCPU, 512 MB |
| Worker, toujours actif | 0.25 vCPU, 256 MB |
| Tâche cron | une minute toutes les heures |
| Postgres | 2 GB, sauvegardes quotidiennes et restauration à un instant précis |
| Fichiers | 5 GB |
| Trafic | 50 GB sortants |
| E-mail | 2,000 messages |
| Équipe | deux personnes |
| Région | dans l'UE |

## La facture, par mois, hors TVA

| Plateforme | Total | Dans la devise du fournisseur | Le poste le plus important | Fenêtre de restauration | E-mail |
|---|---|---|---|---|---|
| **Figala** Pro | **12 €** | 12 € | l'offre ; tout y est compris | n'importe quelle seconde sur 14 jours | inclus, 2,500 |
| **Coolify Cloud** avec un serveur Hetzner | **14.67 €** | $5 + 9.99 € | le serveur ; les mises à jour, les sauvegardes et les incidents sont à votre charge | dumps planifiés uniquement | en supplément |
| **Railway** Pro | **20.02 à 31.38 €** | $21.40 à $33.54 | le web et la base de données ; dépend du taux d'occupation du processeur | environ 4 semaines | en supplément |
| **Fly.io** | **42.78 €** | $45.73 | Managed Postgres, $38, avec une machine de secours | 10 jours | en supplément |
| **Render** Pro | **47.94 €** | $51.25 | l'espace de travail pour deux personnes, $25 | 7 jours | en supplément |
| **Heroku** | **59.98 €** | $64.12 | Postgres Standard-0, $50 | jusqu'à 4 jours | en supplément |
| **Vercel** Pro avec Neon | **75.20 à 142.95 €** | $80.39 à $152.81 | deux sièges, et le temps processeur | 7 jours | en supplément |

Conversion au taux de la Banque centrale européenne du 22 décembre 2026 : 1 € = $1.069. Un e-mail **en supplément** implique un second fournisseur :
Resend, par exemple, est gratuit jusqu'à 100 e-mails par jour et coûte $20 par mois au-delà.

Chaque poste, avec l'hypothèse sur laquelle il repose, figure sur nos pages de comparaison : [Railway](https://figala.dev/compare/railway),
[Render](https://figala.dev/compare/render), [Fly.io](https://figala.dev/compare/fly),
[Heroku](https://figala.dev/compare/heroku), [Vercel](https://figala.dev/compare/vercel) et
[Coolify](https://figala.dev/compare/coolify). Elles présentent aussi un projet personnel et une agence avec dix sites, et indiquent les cas où l'autre
plateforme est plus avantageuse.

## Comment le total peut baisser

- **Sans restauration à un instant précis.** Avec des sauvegardes quotidiennes uniquement, Heroku coûte $23.12, et Fly.io beaucoup moins avec un Postgres que vous exploitez
  vous-même sur une machine. Vous pouvez alors perdre jusqu'à une journée de données.
- **Seul.** L'espace de travail de Render pour une personne n'a pas de frais mensuels : le total est alors d'environ $29, avec moins de trafic inclus et
  une fenêtre de restauration de 3 jours.
- **Sur votre propre serveur.** Le serveur est bon marché ; le prix, c'est votre temps. Comptez les mises à jour, la sauvegarde que vous devez tester, et
  la personne qui est réveillée quand le disque est plein.
- **Sur une offre gratuite.** Pour un test ou un projet annexe. Celle de Figala comprend un service web, une tâche cron et un Postgres avec des sauvegardes
  quotidiennes pour 0 €, mais pas de worker séparé ni de domaine personnalisé, et l'application se met en veille quand personne ne la visite.

## Comment le total peut augmenter

- **Le trafic.** 50 GB, c'est peu. Les plateformes facturées à l'usage et celles qui ont un quota inclus facturent chaque GB au-delà. Consultez
  [Hébergement d'applications à prix fixe](fixed-price-app-hosting.md).
- **Plus de mémoire.** Avec les offres fixes, vous passez à une offre supérieure ; avec celles facturées à l'usage, la facture suit la mémoire.
- **Un deuxième environnement.** Une copie de staging double le web, le worker et la base de données sur la plupart des plateformes.
- **Les personnes.** Certaines plateformes facturent par siège.

## Postgres avec restauration à un instant précis : les plus petites offres

Une sauvegarde quotidienne vous rend l'état de la nuit dernière. La restauration à un instant précis vous rend la minute qui précède le mauvais `DELETE`. Voici les
plus petites offres pour lesquelles nous l'avons trouvée documentée :

| Base de données | Plus petite offre qui l'inclut | Prix par mois | Jusqu'où remonter |
|---|---|---|---|
| **Neon** | Free | $0 | 6 heures |
| **Nodion** | 256 MB avec l'option de sauvegarde | 1.80 € | 7 jours |
| **PlanetScale Postgres** | PS-5, un nœud | $5 | 2 jours |
| **Render** | 256 MB sur un espace de travail Hobby | $6 | 3 jours |
| **Scalingo** | Starter 512 MB | 7.20 € | 7 jours |
| **Crunchy Bridge** | Hobby-0 | $9 et le stockage | 10 jours |
| **UpCloud** | Developer, 1 GB | 9 € | 3 jours |
| **Figala** Pro | 512 MB, dans l'offre avec l'application | 12 € | 14 jours |
| **DigitalOcean** | un nœud, 1 GB | $15 | 7 jours |
| **Sliplane** | PG Starter | 19 € | 7 jours |
| **Ubicloud** | hobby-1 | $19.54 | 7 jours |
| **Fly.io** | Managed Postgres Basic | $38 et le stockage | 10 jours |
| **Heroku** | Standard-0 | $50 | jusqu'à 4 jours |
| **Aiven** | Startup | $75 | 2 jours |
| **Supabase** | Pro avec l'option | $125 | 7 jours |

Railway conserve environ quatre semaines sans frais distincts, mais facture le stockage utilisé ; la fonction est désactivée par défaut. Hostim.dev indique
ne pas en proposer. Pour Northflank, Pethost, Scaleway, Upsun, Zerops, Deploio et Ploi Cloud, nous n'avons rien trouvé à ce sujet dans leur
documentation.

Posez trois questions supplémentaires : la restauration se fait-elle **à côté** de la base de données en service ou par-dessus, combien de temps prend-elle, et
quelqu'un l'a-t-il déjà essayée. Sur Figala, elle se fait dans une nouvelle base de données à côté de l'ancienne ; vous comparez les deux, puis vous basculez. Une fois par mois,
nous restaurons la sauvegarde de chaque Postgres payant dans un cluster temporaire et comptons ses tables et ses lignes, et le résultat figure sur la
page de la base de données. [Bases de données](../databases.md)

## Questions

### Pourquoi la base de données est-elle si chère ?

Un Postgres managé est une machine à part entière, souvent avec une instance de secours, et quelqu'un conserve les sauvegardes. Sur Figala Pro, la
base de données dispose de 512 MB de mémoire et n'a pas d'instance de secours ; une instance de secours sur une deuxième machine est fournie avec Business, 49 €.

### 12 € suffisent-ils quand l'application grandit ?

Pro comprend 1 GB de mémoire et 2 vCPU pour l'application, 5 GB de base de données et 500 GB de trafic. Au-delà, l'étape suivante est Business,
ou une option. L'application ne génère pas de facture d'elle-même : elle atteint une limite, vous recevez un avis et vous décidez.

### Puis-je vérifier les chiffres ?

Oui. Les [sources](sources.md#what-a-small-saas-costs) sont publiques, les hypothèses figurent sur les pages de comparaison. Si vous trouvez une erreur, écrivez à support@figala.dev et nous
la corrigerons.
