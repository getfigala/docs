---
description: Déployez votre première app sur Figala avec votre agent IA ou une seule commande, avant même d'avoir un compte, puis récupérez-la.
nav: Déployer votre première app
updated: 2026-11-20
source: index.md
source_hash: 88a19fbe4f6a942b
translation: machine
---
# Déployer votre première app

<!-- box: fit -->

### À quoi sert Figala

Des apps complètes : services web, workers en arrière-plan, tâches cron, Postgres avec restauration à un instant précis, stockage de fichiers et
e-mail applicatif dans un seul projet, pour un prix mensuel fixe, avec les données dans l'UE (Nuremberg). Votre agent IA peut s'occuper de tout.

### À quoi il ne sert pas

Les calculs sur GPU et l'exécution de modèles d'IA, les fonctions edge, les boîtes mail et les newsletters. Une requête peut durer au maximum 125 secondes et
un envoi de fichier peser au maximum 100 MB.

<!-- /box -->

Cette page vous mène jusqu'à votre première app en ligne. Il y a deux façons de procéder : votre agent la déploie, ou vous lancez une seule commande. Les deux
démarrent sans compte ; à la fin, vous obtenez un lien qui place le projet dans votre compte.

## 1. Connecter votre agent

Le serveur MCP local fait partie de la commande `figala` ; installez-la donc d'abord (Node.js 22 ou plus récent) :

```bash
npm i -g figala
```

Ajoutez-le ensuite à votre agent :

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --scope user figala -- figala mcp
```

#### Codex

```bash
codex mcp add figala -- figala mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "command": "figala", "args": ["mcp"] } } }
```

#### VS Code

```bash
code --add-mcp '{"name":"figala","type":"stdio","command":"figala","args":["mcp"]}'
```

#### claude.ai, ChatGPT

```text
https://mcp.figala.dev/mcp
```

Le serveur hébergé se connecte avec OAuth dans le navigateur. Il ne peut pas voir votre ordinateur ; il déploie donc des dépôts et
des modèles.

<!-- /tabs -->

Les autres agents et les plugins avec skills : [Connecter votre agent](agents.md).

## 2. Lui demander de déployer

Ouvrez le dossier de l'app dans votre agent et écrivez :

<!-- prompt -->

> Mettez cette app sur Figala.

<!-- /prompt -->

L'agent lit le dossier, écrit un `figala.toml` si l'app en a besoin, puis déploie. Si l'app a besoin d'une base de données, il
en crée une et transmet son adresse à l'app sous forme de variable. Le build démarre immédiatement, sans compte.

## 3. Récupérer le projet

À la fin, l'agent vous donne un lien de récupération. Ouvrez-le, connectez-vous avec GitHub, Google ou par e-mail, et le projet est à vous.

1. **Ouvrez le lien.** Il montre ce qui a été déployé : les services, la base de données, l'adresse.
2. **Connectez-vous ou inscrivez-vous.** Le projet passe dans votre organisation personnelle en tant que projet gratuit, à l'adresse `<name>.figala.app`.
   Aucune carte n'est nécessaire ; votre propre domaine et une app qui ne se met jamais en veille sont inclus dans l'offre Pro.
3. **Terminé.** Connectez GitHub, et chaque push est déployé.

Une app déployée avant la connexion vous attend une heure ; un lien de récupération fonctionne pendant 15 minutes, et `figala claim` en génère un
nouveau. Pour en savoir plus : [Déployer avant de se connecter](claim.md).

## 4. La même chose sans agent

Depuis le dossier de l'app, sans rien installer :

```bash
npx figala deploy
```

La CLI empaquette le dossier (sans `.git`, `node_modules`, `.env*` ni ce que `.gitignore` exclut), lance le build, attend
que l'app soit en ligne et affiche l'adresse. Chaque commande propose une sortie `--json` ; sous un agent ou en CI, elle ne pose jamais de
question. Si une connexion est nécessaire, elle se termine avec le code 3 et le lien figure dans la sortie.

## Limites pour le premier jour

| Élément | Limite | Que faire |
|---|---|---|
| Corps de la requête | 100 MB | Envoyez les fichiers volumineux directement vers le stockage de fichiers avec une URL présignée. |
| Temps de réponse | 125 s | La réponse doit avoir commencé dans ce délai ; un traitement plus long relève d'une tâche ou d'un worker. |
| Connexion persistante | 30 s | SSE et WebSocket envoient un heartbeat au moins à cet intervalle. |
| Cookies sous `figala.app` | non isolés | Ne définissez jamais de cookie sur le domaine parent ; utilisez votre propre domaine pour une app sensible. |
| Secrets | pas dans le fichier | Les clés et les mots de passe sont des variables (`figala env set`), jamais dans `figala.toml`. |

Toutes les limites, en toute transparence : [Limites](limits.md).

## Et ensuite

<!-- next -->

- [Frameworks](frameworks/README.md) : Next.js, Nuxt, React Router, Nitro et Astro, avec la configuration testée.
- [figala.toml](figala-toml.md) : services, bases de données et variables dans un seul fichier.
- [Domaines personnalisés](domains.md) : les enregistrements à créer, par fournisseur DNS, avec le domaine racine (apex).

<!-- /next -->
