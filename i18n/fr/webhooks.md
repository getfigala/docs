---
description: Notifications de Figala par e-mail, webhook, Slack, Discord et Telegram : les événements, la requête webhook signée et comment la vérifier, les nouvelles tentatives pendant 24 heures, et comment connecter chaque canal.
nav: Notifications et webhooks
updated: 2026-12-05
source: webhooks.md
source_hash: 4f33184b944616d3
translation: machine
---
# Notifications et webhooks

Figala vous prévient quand quelque chose demande votre attention : un déploiement a échoué, un domaine est en ligne, une limite est proche, une
sauvegarde échoue. Chaque événement peut être envoyé par e-mail, à votre propre endpoint sous forme de webhook signé, et vers Slack, Discord ou
Telegram. Vous choisissez événement par événement sur la page **Notifications** des paramètres de votre organisation, ou avec
l'[API](/docs/api).

## Canaux

| Canal | Comment le connecter | Ce qui arrive |
|---|---|---|
| E-mail | toujours actif | un message à chaque propriétaire et administrateur ayant une adresse vérifiée |
| Webhook | une URL https qui vous appartient | un `POST` JSON signé pour chaque événement |
| Slack | une URL de webhook entrant (`https://hooks.slack.com/services/…`) | un court message avec un lien |
| Discord | une URL de webhook de salon (`https://discord.com/api/webhooks/…`) | un court message avec un lien ; les mentions sont désactivées |
| Telegram | un lien à usage unique vers le bot Figala, dans une conversation privée ou un groupe | un court message avec un lien |

Une organisation peut avoir jusqu'à 10 canaux. Un nouveau canal Slack, Discord ou Telegram reçoit immédiatement un message de test.
Les destinations sont stockées chiffrées ; le tableau de bord et l'API n'affichent que l'hôte et les quatre derniers caractères.

## Événements

| Événement | Quand | E-mail par défaut |
|---|---|---|
| `deployment.failed` | un build ou un démarrage a échoué, dans n'importe quel environnement | oui |
| `deployment.succeeded` | un nouveau déploiement est en ligne en production | non |
| `deployment.rolled_back` | un rollback est en ligne en production | non |
| `deployment.created` | un déploiement a été mis en file d'attente | non |
| `preview.approval_required` | une pull request provenant d'un fork attend votre approbation | oui |
| `job.finished` | une tâche ponctuelle s'est terminée ou a échoué | non |
| `service.crashed` | un service en ligne en production redémarre sans cesse : 3 redémarrages en 10 minutes, ou 4 en 30 ; `data.restarts` contient le nombre et la fenêtre, `data.exit` le dernier code de sortie | oui |
| `service.oom` | un service en ligne en production a manqué de mémoire et a été redémarré ; `data.memory.limit_mb` est sa limite, `data.memory.plan_limit_mb` la mémoire applicative du projet selon son offre, `data.memory.instances` le nombre d'instances sur lesquelles il tourne (elles se partagent cette mémoire) | oui |
| `domain.verified` | un domaine personnalisé est vérifié et son certificat est en cours d'émission | oui |
| `certificate.issued` | un domaine personnalisé est en ligne en HTTPS | oui |
| `domain.failed` | la configuration d'un domaine personnalisé est bloquée ou ses enregistrements ont disparu | oui |
| `domain.down` | un domaine personnalisé en ligne ne répond plus (trois vérifications consécutives depuis l'extérieur : pas de connexion ou une réponse 5xx) ; une fois par panne | oui |
| `domain.recovered` | le domaine répond de nouveau après une panne ; `data.domain.down_minutes` en indique la durée | oui |
| `certificate.expiring` | le certificat d'un domaine personnalisé en ligne expire dans moins de 7 jours (le renouvellement est bloqué) | oui |
| `mail.domain_verified` | un domaine d'envoi pour l'e-mail applicatif est prêt | oui |
| `mail.domain_failed` | un domaine d'envoi ne peut pas envoyer (enregistrements disparus, configuration expirée, mis en pause) | oui |
| `mail.suspended` | l'envoi d'e-mails applicatifs a été suspendu (rebonds ou plaintes au-delà du seuil) | oui |
| `quota.warning` | une limite est à 80 % | oui |
| `quota.reached` | une limite est atteinte | oui |
| `project.plan_changed` | un projet est passé à une autre offre, par exemple de retour à l'offre gratuite à la fin d'un contrat payant | oui |
| `project.paused` | un projet gratuit est mis en pause après 7 jours sans trafic réel | toujours |
| `project.deletion_warning` | un projet gratuit en pause sera supprimé dans 30 ou dans 7 jours ; un export récent de ses données est en préparation, téléchargeable sur la page du projet pendant 7 jours une fois terminé | toujours |
| `project.deleted` | un projet gratuit en pause a été supprimé après six mois | toujours |
| `billing.payment_failed` | un paiement a échoué | toujours |
| `database.backup_failed` | la sauvegarde continue d'une base de données échoue | oui |
| `database.restore_test_failed` | le test de restauration mensuel d'une base de données a échoué | oui |
| `database.restored` | une restauration est terminée | non |
| `security.scan_findings` | la vérification avant déploiement a trouvé un secret dans le code, une vulnérabilité critique ou un `.env` commité | toujours |
| `maintenance.scheduled` | Figala a annoncé une maintenance de la plateforme : planifiée au moins 5 jours à l'avance, ou un correctif de sécurité urgent avec un préavis plus court ; `data.maintenance` contient le titre, le type, le début, la fin et les composants concernés | toujours |
| `maintenance.reminder` | la maintenance annoncée commence dans 24 heures | toujours |
| `maintenance.canceled` | la maintenance annoncée n'aura pas lieu ; `data.maintenance.cancel_reason` en indique la raison | toujours |

`service.crashed` et `service.oom` arrivent au plus une fois par heure par service, et chacun au plus une fois par jour pour le même
déploiement ; ils restent silencieux pendant que le service est en cours de déploiement, en veille ou arrêté. Un crash pendant un déploiement arrive sous la forme de `deployment.failed`.

L'e-mail ne peut pas être désactivé pour `billing.payment_failed`, `security.scan_findings`, les événements des projets gratuits
(`project.paused`, `project.deletion_warning`, `project.deleted`) et la maintenance de la plateforme (`maintenance.*` ; l'état
en temps réel et chaque incident se trouvent sur https://status.getfigala.com). Un nouveau canal webhook, Slack, Discord ou Telegram reçoit
les déploiements échoués et ceux mis en ligne, les crashs et les redémarrages pour manque de mémoire en production, les préversions (preview) en attente d'approbation,
les domaines, les événements des projets gratuits, les sauvegardes et tests de restauration en échec, les problèmes de sécurité détectés et la maintenance de la plateforme ; vous pouvez modifier cela événement par
événement.

## La requête webhook

```http
POST /your/endpoint HTTP/1.1
Content-Type: application/json
User-Agent: Figala-Webhooks/1 (+https://figala.dev/docs/webhooks)
Figala-Event: deployment.failed
Figala-Event-Id: evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB
Figala-Delivery: 01JD7Q2X6B8N4P2R7S5T3V9W1X
Figala-Signature: t=1763812345,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd

{"id":"evt_01JD7Q2X5V3M9K8T4R6W1Y0ZAB","type":"deployment.failed","created_at":"2026-11-22T10:12:25.000Z",
 "org":{"id":"…","slug":"acme"},"project":{"id":"…","name":"shop"},
 "data":{"deployment":{"id":"…","status":"failed","trigger":"build","reason":"build.step_failed: …"},
         "service":{"id":"…","name":"web"},"environment":{"id":"…","name":"production","kind":"production"}}}
```

- `id` est identique à chaque nouvelle tentative du même événement : traitez chaque `id` une seule fois.
- `ping` est l'événement de test (depuis **Envoyer un test** sur la page, ou `POST /v1/webhooks/{id}/test`).
- Répondez avec n'importe quel code `2xx` dans les 10 secondes. Les redirections ne sont pas suivies.

## Vérifier la signature

Le secret de signature (`fgl_whsec_…`) n'est affiché qu'une fois, lorsque vous créez le webhook ou renouvelez son secret. La signature est
`v1 = hex(HMAC-SHA256(secret, "<t>.<raw body>"))`. Calculez-la sur le corps brut, avant d'analyser le JSON, et rejetez un
`t` qui s'écarte de plus de 5 minutes de votre horloge.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

export function verifyFigala(header, rawBody, secret, toleranceSeconds = 300) {
  const parts = Object.groupBy(header.split(","), (p) => p.slice(0, p.indexOf("=")));
  const t = Number(parts.t?.[0]?.slice(2));
  if (!Number.isInteger(t) || Math.abs(Date.now() / 1000 - t) > toleranceSeconds) return false;
  const expected = createHmac("sha256", secret).update(`${t}.`).update(rawBody).digest();
  return (parts.v1 ?? []).some((p) => {
    const got = Buffer.from(p.slice(3), "hex");
    return got.length === expected.length && timingSafeEqual(got, expected);
  });
}
```

Après un renouvellement du secret, chaque requête porte deux valeurs `v1` pendant 24 heures, l'une calculée avec le nouveau secret et l'autre avec le
précédent, ce qui vous permet de basculer sans manquer d'événement.

## Nouvelles tentatives

Une livraison qui ne reçoit pas de `2xx` est retentée environ 1 minute, 5 minutes, 30 minutes, 2 heures, 6 heures, 12 heures
et 24 heures après l'événement (8 tentatives). Un `429` avec `Retry-After` est respecté. Après 10 livraisons échouées consécutives,
le canal est désactivé et les propriétaires reçoivent un e-mail ; réactivez-le sur la page. Les canaux Slack et Discord sont
désactivés immédiatement lorsque la destination n'existe plus (le canal a été archivé ou le webhook supprimé), Telegram lorsque le bot
a été bloqué ou retiré du groupe. Les 50 dernières livraisons d'un canal, avec le code de réponse, figurent sur la page
et à `GET /v1/notification-channels/{id}/deliveries` ; une livraison échouée peut être renvoyée.

## Adresses des webhooks

L'URL doit commencer par `https://`, ne contenir ni nom d'utilisateur ni mot de passe, utiliser le port 443 ou 1024-65535, et ne se résoudre
qu'en adresses publiques. Cela est vérifié lorsque vous ajoutez le webhook, puis de nouveau avant chaque requête, et la requête est envoyée à
l'adresse qui a été vérifiée.

## Connecter Slack, Discord ou Telegram

- **Slack :** dans Slack, créez un webhook entrant pour le canal (une app avec les Webhooks entrants activés), copiez son
  URL et collez-la sur la page sous **Slack**.
- **Discord :** dans les paramètres du salon, **Intégrations**, **Webhooks**, créez un webhook, copiez son URL et collez-la sous
  **Discord**.
- **Telegram :** choisissez **Connecter** sous **Telegram**. Le lien ouvre le bot Figala ; appuyez sur **Démarrer** (ou choisissez un groupe auquel
  ajouter le bot). Le lien est valable 30 minutes et ne fonctionne qu'une fois.
