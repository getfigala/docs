---
description: "Exporter un projet Figala et passer à un autre fournisseur, à votre propre infrastructure ou partir avec effacement (règlement de l'UE sur les données) : le contenu et les formats de l'export, les commandes de restauration, les étapes du changement de fournisseur, les restrictions connues et les interfaces ouvertes."
nav: Export et changement de fournisseur
updated: 2026-12-16
source: export.md
source_hash: 410d75b6dd95b012
translation: machine
---
# Export et changement de fournisseur

Tout ce que vous exécutez sur Figala peut être exporté, gratuitement, à tout moment et sans préavis. Cette page constitue le plan de sortie
au titre du règlement de l'UE sur les données (règlement (UE) 2023/2854, articles 25 et 26) : la procédure, les outils, les formats, les restrictions
connues et la façon d'estimer la durée. Le volet contractuel figure dans les [Conditions de changement de fournisseur et d'export](/legal/switching).

## Lancer un export

Un export contient l'ensemble du projet : chaque base de données, chaque volume, chaque variable, les paramètres et le dernier code source téléversé.

| Où | Comment |
|---|---|
| Tableau de bord | Paramètres du projet, Export |
| CLI | `figala export --download ./export` (attend la fin, puis enregistre chaque partie dans le dossier) |
| API | `POST /v1/projects/{id}/export`, puis `GET /v1/exports/{id}` jusqu'à ce que `status` vaille `ready` |
| MCP | `export_project` |

Seuls les propriétaires et les administrateurs peuvent lancer un export, car il contient tous les secrets. Les parties sont assemblées à partir d'instantanés récents
et restent téléchargeables pendant 7 jours. `GET /v1/exports/{id}` fournit un lien signé pour chaque partie terminée, valable une heure ;
chaque requête fournit de nouveaux liens et est enregistrée dans le journal d'audit.

## Contenu de l'export

| Chemin dans l'export | Contenu | Format et norme | Restauration |
|---|---|---|---|
| `figala.toml` | services, bases de données, volumes, stockage de fichiers, paramètres de l'e-mail applicatif | TOML 1.0 ; le schéma figure dans [figala.toml](/docs/figala-toml) | lu par `figala deploy`, ou à transposer dans la configuration de votre nouvelle plateforme |
| `variables.json` | les variables de toutes les portées, avec les secrets | JSON (RFC 8259) | à importer dans le gestionnaire de secrets de la nouvelle plateforme |
| `env/<service>.env` | les variables d'exécution résolues de chaque service | dotenv (`KEY=value`, une par ligne) | `--env-file` dans Docker, ou à charger avec source |
| `databases/<name>.dump` | base de données Postgres | dump Postgres au format custom | `pg_restore --no-owner --dbname=<target> databases/<name>.dump` |
| `databases/<name>.sql.gz` | base de données MariaDB | dump SQL, gzip | `gunzip -c databases/<name>.sql.gz \| mariadb <target>` |
| `databases/<name>.rdb` | base de données Valkey | fichier RDB (Valkey et Redis) | à placer dans le répertoire de données sous le nom `dump.rdb` avant le démarrage |
| `volumes/<name>.tar.gz` | un volume | tar, gzip | `tar -xzpf volumes/<name>.tar.gz -C <target>` (en tant que root, les propriétaires et les permissions sont conservés) |
| `file-storage/<bucket>.json` | la liste des objets de chaque bucket | JSON | copiez les objets avec la clé S3 du bucket (ci-dessous) |
| `source/` | le dernier code source téléversé de chaque service | les fichiers tels que téléversés | build à lancer sur la nouvelle plateforme ; le code provenant de GitHub reste dans votre dépôt |
| `manifest.json`, `README.md` | les parties avec leur taille, les étapes ci-dessus | JSON, Markdown | |

Les objets du stockage de fichiers ne sont pas copiés dans l'export : ils restent dans le bucket jusqu'à la suppression du compte, et
vous les copiez directement avec n'importe quel outil S3. Obtenez la clé du bucket avec `GET /v1/buckets/{id}/credentials`, puis par exemple :

```bash
rclone copy figala:<bucket> ./files   # an rclone remote of type s3, provider Cloudflare, with the key and the endpoint
```

## Ce que vous pouvez emporter d'autre

| Données | Comment |
|---|---|
| Image de conteneur de la version en cours d'exécution | sur demande, gratuitement : écrivez à support@figala.dev en indiquant le projet et le service. Vous recevez une archive d'image OCI (OCI Image Format Specification), chargeable avec `docker load`, `podman load` ou `skopeo copy oci-archive:...` |
| Journaux de l'application, du build et du déploiement | `GET /v1/services/{id}/logs`, `GET /v1/builds/{id}/logs` (dans la durée de conservation prévue par l'offre) |
| Historique des déploiements, consommation, domaines, membres et rôles, paramètres de notification, journal d'audit | via l'API, en JSON ([API](/docs/api)) |
| Journal de remise et liste de suppression de l'e-mail applicatif | `GET /v1/projects/{id}/mail/log`, `GET /v1/projects/{id}/mail/suppressions` |
| Factures | PDF, sur la page Facturation |

Ne sont pas exportables, car ils ne concernent que le fonctionnement interne de la plateforme : les journaux et les métriques internes des
composants propres à la plateforme, la configuration de notre infrastructure, nos règles de détection des abus et nos logiciels. Les clés
privées qui signent votre e-mail applicatif restent chez nous ; le nouveau fournisseur crée les siennes.

## Changer de fournisseur ou partir

Utilisez l'option de changement de fournisseur du formulaire de résiliation (Facturation, Résilier les contrats ici), ou
`POST /v1/orgs/{org}/cancellations` avec `switching`, ou écrivez à legal@figala.dev. Cela fonctionne pour l'ensemble de l'abonnement ou
pour un seul projet.

```bash
curl -X POST https://api.figala.dev/v1/orgs/$ORG/cancellations -H "authorization: Bearer $FIGALA_TOKEN" \
  -H "content-type: application/json" -d '{
    "scope": "subscription", "name": "Ada Example", "confirmation_email": "ada@example.com",
    "switching": { "kind": "provider", "destination": "Example Cloud", "transitional_days": 30 }
  }'
```

| `kind` | Ce qui se passe |
|---|---|
| `provider` | passage à un autre fournisseur : le délai de préavis (le reste du cycle payé, deux mois au maximum, y compris en facturation annuelle), puis la transition que vous avez choisie (0-30 jours) au tarif habituel |
| `on_premises` | migration vers votre propre infrastructure : comme `provider` |
| `erase` | départ sans changement de fournisseur : le contrat prend fin à l'issue du délai de préavis, et les données sont effacées juste après (elles peuvent être restaurées sur demande pendant 7 jours) ; `keep_data: true` les garde à la place téléchargeables pendant 76 jours |

Pendant le changement de fournisseur :

- **Le changement est terminé :** `POST /v1/orgs/{org}/cancellations/{id}/completed`, ou le bouton de la page Facturation. Le
  contrat prend alors fin le plus tôt possible : à la fin du délai de préavis, ou environ une heure plus tard si celui-ci est déjà écoulé.
- **Non terminé :** `POST /v1/orgs/{org}/cancellations/{id}/not-completed`. Le contrat continue au tarif habituel jusqu'à ce que
  vous envoyiez une nouvelle notification de changement de fournisseur ; rien ne s'arrête et rien n'est effacé. Écrivez à support@figala.dev pour nous indiquer ce qui a bloqué.
- **Plus de temps :** `POST /v1/orgs/{org}/cancellations/{id}/transition` avec `ends_at`. La transition peut être prolongée une fois, de 12
  mois au maximum, et raccourcie jusqu'à la fin du délai de préavis, et ce jusqu'à une heure avant son terme.
- Sans message de votre part, le changement est considéré comme terminé à la fin de la transition ; nous vous posons la question par e-mail sept jours avant.

Après la fin, les frais déjà payés pour la période postérieure à la fin sont remboursés au moyen d'un avoir. Un projet ayant changé de fournisseur ne
revient pas à l'offre gratuite, sauf si vous définissez `stay_free: true` ; il s'arrête, et ses données peuvent être exportées pendant 76 jours. Ensuite, les
données sont effacées ; elles peuvent être restaurées sur demande pendant 7 jours supplémentaires, puis elles sont effacées définitivement, sauvegardes comprises, et nous
le confirmons par e-mail. Les factures sont conservées conformément à la loi.

## La procédure

1. **Préparez la cible.** Créez les services, les bases de données et les buckets sur la nouvelle plateforme ; `figala.toml` liste ce dont vous avez besoin.
2. **Export d'essai.** Lancez un export tôt : `manifest.json` indique la taille de chaque partie et l'export montre combien de temps il a pris.
   C'est votre estimation de durée pour l'export final.
3. **Configurez l'e-mail en premier.** L'e-mail applicatif s'arrête dès que les enregistrements de votre domaine ne pointent plus vers nous : configurez le nouvel expéditeur avant
   de déplacer le domaine.
4. **Arrêtez les écritures, export final.** Un export est un instantané : ce que votre application écrit ensuite n'y figure pas. Mettez l'application
   en mode maintenance ou réduisez-la à zéro (`figala scale 0 --service <service>`), puis exportez à nouveau.
5. **Restaurez** avec les commandes du tableau ci-dessus, et copiez le stockage de fichiers.
6. **Déplacez les domaines.** Abaissez le TTL de l'enregistrement DNS la veille ; les résolveurs peuvent utiliser l'ancienne adresse jusqu'à l'expiration de l'ancien TTL.
7. **Indiquez-nous** que le changement de fournisseur est terminé.

## Estimer la durée

La durée correspond essentiellement à la taille des données divisée par le débit du maillon le plus lent : notre export, votre téléchargement et la
restauration sur la cible. Le fichier `manifest.json` de l'export indique la taille de chaque partie, et un export d'essai donne la durée de
notre côté (`started_at` et `finished_at` de `GET /v1/exports/{id}`). La durée de restauration de Postgres dépend des index ; `pg_restore --jobs=<n>` restaure les tables en parallèle. Pour un stockage
de fichiers volumineux, copier les objets directement depuis le bucket avec `rclone copy --transfers=<n>` est la méthode la plus rapide.

## Supprimer un projet et le restaurer

La suppression d'un projet (`figala projects delete <project> --yes`, `DELETE /v1/projects/{id}`) arrête immédiatement ses applications et retire
ses adresses publiques, ses domaines personnalisés, ses domaines d'e-mail applicatif et ses identifiants SMTP. Ses volumes, bases de données, stockage
de fichiers, variables, images et sauvegardes sont conservés pendant 7 jours, et le projet peut être restauré :

```sh
figala projects deleted                 # the restorable projects and until when
figala projects restore <project>       # POST /v1/deleted-projects/{id}/restore
```

Le projet restauré retrouve les données qu'il avait au moment de la suppression, et ses applications redémarrent. Ajoutez à nouveau ses domaines personnalisés
(`figala domains add <host>` ; ils restent réservés à votre organisation pendant 30 jours), ainsi que ses domaines d'e-mail applicatif et ses identifiants
SMTP. Un projet payant reste payant si sa période payée n'est pas terminée ; sinon, il revient à l'offre gratuite s'il en respecte les limites,
ou reste arrêté jusqu'à ce que vous souscriviez à nouveau une offre.

Après 7 jours, le projet est supprimé définitivement, sauvegardes comprises. Pour l'effacer immédiatement, sans attendre les 7 jours :
`figala projects delete <project> --erase-now --yes` (`DELETE /v1/projects/{id}?erase=now`), ou, pour un projet déjà
supprimé, `figala projects erase <project> --yes` (`POST /v1/deleted-projects/{id}/erase`). Son espace de noms, ses volumes et ses
bases de données disparaissent en quelques minutes, son stockage de fichiers et ses sauvegardes dans l'heure, ses images dans la journée. Cette opération est irréversible.

Un service supprimé peut lui aussi être restauré pendant 7 jours, avec son volume et son adresse : `figala services deleted`, puis
`figala services restore <name>` (`POST /v1/services/{id}/restore`).

## Interfaces et normes ouvertes

| Interface | Spécification |
|---|---|
| API REST | OpenAPI 3.1, `https://api.figala.dev/v1/openapi.json` |
| Postgres | le protocole frontend/backend de PostgreSQL, les clients standard et `pg_dump` |
| MariaDB | le protocole client/serveur de MariaDB, les clients standard |
| Stockage de fichiers | l'API Amazon S3 (le sous-ensemble pris en charge par Cloudflare R2) |
| E-mail applicatif | SMTP (RFC 5321) avec TLS |
| Images de conteneur | spécifications OCI Image Format et OCI Distribution |
| Fichiers de données | JSON (RFC 8259), TOML 1.0, tar et gzip (RFC 1952), dotenv |

Toutes sont ouvertes et gratuites, pour vous comme pour le fournisseur vers lequel vous migrez.
