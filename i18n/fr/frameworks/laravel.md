---
description: Déployer une application Laravel avec PostgreSQL sur des serveurs dans l'UE : le figala.toml testé avec FrankenPHP, une clé d'application générée, les migrations avant chaque mise en production, HTTPS derrière le proxy, les files d'attente, les fichiers, l'e-mail, les limites et que faire en cas d'échec.
updated: 2026-12-24
source: frameworks/laravel.md
source_hash: 60089c80d0ca6682
translation: machine
---
# Déployer Laravel sur Figala

Figala exécute votre application Laravel avec FrankenPHP sur des serveurs dans l'UE, avec une base de données PostgreSQL gérée, des domaines personnalisés et
l'e-mail. Ce guide a été vérifié avec une nouvelle application Laravel 13 sur PHP 8.3 et Node 24 le 2026-12-24.

L'offre gratuite exécute une application avec son propre PostgreSQL sans carte bancaire ; l'application se met en veille après 15 minutes sans requête et se réveille à
la suivante. L'offre Pro coûte 12 € par mois et par projet hors TVA : pas de mise en veille, un domaine personnalisé, une restauration à n'importe quelle seconde des 14 derniers jours
([tarifs](https://figala.dev/pricing.md)).

## Déployer

- **Depuis votre dossier :** `npx figala deploy`. La CLI empaquette le dossier sans `.env*`, `.git` ni les paquets installés, lance le build et
  attend que l'application soit en ligne. Sans compte, elle déploie quand même et affiche un lien pour récupérer l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`) ; chaque push sur la branche
  déclenche un déploiement et, avec l'offre Pro, chaque pull request obtient une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **Depuis le modèle :** `figala templates deploy laravel --repo my-app`.

Figala effectue le build avec Railpack : un `composer.json` accompagné d'un fichier `artisan` en fait une application Laravel. Le build exécute `composer install` et, s'il
existe un `package.json`, `npm install` et `npm run build` pour Vite. La racine web est `public`. La version de PHP provient de `composer.json` :
`^8.3` donne PHP 8.3, `^8.4` donne 8.4.

## Configuration

Ce `figala.toml`, placé à la racine du dépôt, est celui que nous avons exécuté :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
# A new database may still restart in its first minutes: the migration retries twice.
predeploy = "php artisan migrate --force || { sleep 20; php artisan migrate --force; } || { sleep 40; php artisan migrate --force; }"
health = "/up"

[services.web.env]
APP_ENV = "production"
APP_DEBUG = "false"
APP_SECRET = { generate = "secret" }
APP_URL = "${{web.PUBLIC_URL}}"
LOG_CHANNEL = "stderr"
DB_CONNECTION = "pgsql"
DB_URL = "${{db.DATABASE_URL}}"
RAILPACK_SKIP_MIGRATIONS = "true"

[databases.db]
engine = "postgres"
```

Trois petites modifications dans l'application l'accompagnent :

1. **L'extension PostgreSQL**, dans la partie `require` de `composer.json` : `"ext-pdo_pgsql": "*"`. Railpack installe les extensions PHP que
   `composer.json` mentionne.
2. **La clé d'application** issue du secret généré, dans `config/app.php`. Elle est créée lors du premier déploiement et reste la même ensuite. Si vous
   avez déjà une `APP_KEY`, définissez-la plutôt avec `figala env set APP_KEY=...`, et elle est prioritaire :

   ```php
   'key' => env('APP_KEY') ?: (env('APP_SECRET') ? 'base64:'.base64_encode(hex2bin(env('APP_SECRET'))) : null),
   ```

3. **HTTPS derrière le proxy**, dans `bootstrap/app.php` ; sans cela, Laravel écrit des liens en `http://` :

   ```php
   ->withMiddleware(function (Middleware $middleware): void {
       $middleware->trustProxies(at: '*');
   })
   ```

   Seuls le proxy de Figala et les propres services du projet peuvent atteindre l'application ; leur faire confiance est donc sans risque ici.

Rôle des lignes de `figala.toml` :

- `predeploy` s'exécute une fois par déploiement avec la nouvelle image, avant la bascule du trafic ; si une migration échoue, l'ancienne version continue
  de servir le trafic.
- `RAILPACK_SKIP_MIGRATIONS` désactive la seconde migration que le script de démarrage de Railpack exécuterait à chaque démarrage. Le script crée toujours le lien vers le
  disque public, vide le cache et met en cache la configuration, les routes et les vues avec les variables de l'application en cours d'exécution.
- `APP_URL` est l'adresse `figala.app` de l'application. Après avoir connecté votre propre domaine, donnez-lui cette valeur : `APP_URL = "https://www.example.com"`.
- `/up` est la route de contrôle de santé propre à Laravel.

Le contrôle de santé (`health`) doit répondre avec un code 2xx lorsque l'application est prête ; jusque-là, aucun trafic n'est basculé vers la nouvelle version.

## Laravel sur Figala

- **Les sessions, le cache et la file d'attente** utilisent la base de données dans une nouvelle application Laravel ; ils fonctionnent donc sans rien d'autre.
- **Commandes Artisan :** `figala run -- php artisan tinker` s'exécute sur votre machine avec les variables du service et accède à la base de données par
  un tunnel.
- **Le worker de file d'attente** (à partir de l'offre Pro) est un second service dans le même `figala.toml`, avec `type = "worker"`, les mêmes valeurs `[env]` et
  `start = "php artisan queue:work --max-time=3600"`.
- **Le planificateur** est un service cron : `type = "cron"`, `schedule = "*/5 * * * *"` et `command = "php artisan schedule:run"`. Les planifications sont en UTC.
- **Les fichiers téléversés** ne restent pas sur le disque de l'application après un déploiement : utilisez le [stockage de fichiers](../storage.md) avec le disque `s3` de Laravel
  (`league/flysystem-aws-s3-v3`), ou un volume.
- **E-mail :** activez l'[e-mail applicatif](../email.md) et définissez `MAIL_MAILER = "smtp"` et `MAIL_URL = "${{mail.SMTP_URL}}"`.

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP) ; les références de type `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet. En savoir plus : [Variables et secrets](../variables.md).
- Une nouvelle variable est un secret (masqué, jamais affiché de nouveau), sauf si son nom porte un préfixe public. Les variables `VITE_` sont publiques et sont transmises
  au build.

## Combien de temps cela prend

Notre application de test est passée de `figala deploy` à une adresse en ligne en 7 minutes 39 secondes le 2026-12-24, pour le premier build d'un nouveau projet : PHP avec
ses extensions, Node, les paquets Composer et npm et le build Vite partent tous d'un stockage de build vide. La même application,
déployée de nouveau sans modification, a pris 1 minute.

## En cas d'échec

- `figala deploy --json` renvoie la cause et un correctif ; un agent appelle `explain_failure`.
- Les causes les plus fréquentes : `could not find driver` signifie que `ext-pdo_pgsql` est absent de `composer.json` ; `No application encryption key`
  signifie que ni `APP_KEY` ni `APP_SECRET` n'est définie ; un `composer.lock` créé avec une version de PHP plus récente que celle de `composer.json` bloque
  `composer install`.
- Journaux : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
- Les valeurs que chaque application doit respecter (taille des requêtes, mémoire de build, sandbox) : [Limites](../limits.md).
