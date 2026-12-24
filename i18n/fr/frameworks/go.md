---
description: Déployer un service web Go avec PostgreSQL sur des serveurs situés dans l'UE : aucun Dockerfile nécessaire, le figala.toml testé, les migrations avec le même binaire, les limites et que faire en cas d'échec.
updated: 2026-12-24
source: frameworks/go.md
source_hash: 7e9ffc8ad9a94faf
translation: machine
---
# Déployer une application Go sur Figala

Figala compile votre module Go en un seul binaire statique et l'exécute sur des serveurs situés dans l'UE, avec une base de données PostgreSQL gérée,
des domaines personnalisés et l'e-mail. Ce guide a été vérifié avec Go 1.27, `net/http` et pgx 5.13 le 2026-12-24. Les applications Gin, Echo, Chi et
Fiber démarrent de la même manière.

L'offre gratuite fait fonctionner une application avec son propre PostgreSQL, sans carte bancaire ; l'application se met en veille après 15 minutes sans requête et se réveille à
la suivante. L'offre Pro coûte 12 € par mois et par projet, hors TVA : pas de mise en veille, un domaine personnalisé, une restauration à n'importe quelle seconde des 14 derniers jours
([tarifs](https://figala.dev/pricing.md)).

## Déployer

- **Depuis votre dossier :** `npx figala deploy`. La CLI empaquette le dossier sans `.env*`, `.git` ni les paquets installés, lance le build et
  attend que l'application soit en ligne. Sans compte, elle déploie quand même et affiche un lien pour récupérer l'application.
- **Depuis GitHub :** connectez le dépôt (`figala git connect owner/name`, ou `connect_git`) ; chaque push sur la branche
  déclenche un déploiement et, avec l'offre Pro, chaque pull request reçoit une préversion (preview) avec sa propre adresse.
- **Avec votre agent IA :** demandez-lui de mettre l'application en ligne sur Figala et donnez-lui `https://figala.dev/agents.md`.
- **Depuis le modèle :** `figala templates deploy go --repo my-app`.

Figala effectue le build avec Railpack : la présence d'un `go.mod` à la racine en fait une application Go, et sa ligne `go` détermine la version. Le binaire
s'appelle `out` et se trouve dans le répertoire de travail. Si vous avez plusieurs commandes sous `cmd/`, indiquez celle à compiler :
`figala env set RAILPACK_GO_BIN=server --build`.

## Configuration

Ce `figala.toml`, à la racine du dépôt, est celui que nous avons exécuté :

```toml
"$schema" = "https://figala.dev/schema/figala.json"

[services.web]
primary = true
start = "./out"
predeploy = "./out migrate"
health = "/health"

[services.web.env]
DATABASE_URL = "${{db.DATABASE_URL}}"

[databases.db]
engine = "postgres"
```

- `predeploy` s'exécute une fois par déploiement avec la nouvelle image, avant la bascule du trafic ; en cas d'échec, l'ancienne version continue de
  répondre. La chaîne d'outils Go n'est pas présente dans l'image finale : la migration est donc un mode de votre propre binaire, et non un `go run`.

Le contrôle de santé (`health`) doit répondre 2xx lorsque l'application est prête ; d'ici là, aucun trafic n'est basculé vers la nouvelle version.
## Go sur Figala

- **Le port et la base de données** proviennent de l'environnement :

  ```go
  package main

  import (
  	"context"
  	"log"
  	"net/http"
  	"os"

  	"github.com/jackc/pgx/v5/pgxpool"
  )

  func main() {
  	ctx := context.Background()
  	pool, err := pgxpool.New(ctx, os.Getenv("DATABASE_URL"))
  	if err != nil {
  		log.Fatal(err)
  	}
  	if len(os.Args) > 1 && os.Args[1] == "migrate" {
  		if _, err := pool.Exec(ctx, "create table if not exists visits (id serial primary key)"); err != nil {
  			log.Fatal(err)
  		}
  		return
  	}
  	http.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
  		if err := pool.Ping(r.Context()); err != nil {
  			http.Error(w, "database error", http.StatusServiceUnavailable)
  		}
  	})
  	log.Fatal(http.ListenAndServe(":"+os.Getenv("PORT"), nil))
  }
  ```

- **Les outils de migration** tels que goose ou golang-migrate fonctionnent comme bibliothèque dans ce mode, avec les fichiers SQL intégrés au binaire
  (`//go:embed`).
- **Les fichiers placés à côté du binaire** (modèles, fichiers statiques) sont lus depuis le répertoire de travail ; `embed` évite d'avoir à se poser la question.
- **Travail en arrière-plan :** un deuxième service avec `start = "./out worker"` dans le même `figala.toml` (à partir de l'offre Pro), ou un service
  `cron`.
- **Les WebSockets et les server-sent events** fonctionnent ; envoyez un heartbeat au moins toutes les 30 secondes.

## Variables d'environnement

- Définissez-les avec `figala env set KEY=value` ou `set_env` (MCP) ; les références de type `${{db.DATABASE_URL}}` pointent vers les
  ressources du projet. Pour en savoir plus : [Variables et secrets](../variables.md).
- Une nouvelle variable est un secret (masqué, jamais réaffiché), sauf si son nom comporte un préfixe public.

## Combien de temps cela prend

Notre application de test est passée de `figala deploy` à une adresse en ligne en 4 minutes 9 secondes le 2026-12-24, lors du premier build Go du projet.
Les builds suivants réutilisent les paquets installés.

## En cas d'échec

- `figala deploy --json` renvoie la cause et une correction ; un agent appelle `explain_failure`.
- Les causes les plus fréquentes : l'application écoute sur un port fixe au lieu de `PORT`, `go.sum` n'est pas commité, ou le package main ne se trouve ni à la racine
  ni sous `cmd/`.
- Journaux : `figala logs --since 1h` (l'application) et `figala logs --build` (le dernier build).
- Les valeurs que chaque application doit respecter (taille des requêtes, mémoire de build, sandbox) : [Limites](../limits.md).
