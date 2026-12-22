---
description: Connectez Claude Code, Codex, Cursor, VS Code, GitHub Copilot, claude.ai ou tout autre agent à Figala, avec le serveur MCP, la CLI ou le plugin.
nav: Connecter votre agent
updated: 2026-11-20
source: agents.md
source_hash: 23c1796c9156dc3a
translation: machine
---
# Connecter votre agent

Votre agent travaille avec Figala de l'une des trois façons suivantes. Utilisez-en une seule ; n'ajoutez pas deux serveurs sous le même nom.

| Méthode | Ce qui peut être déployé | Connexion |
|---|---|---|
| **Serveur MCP local** (`figala mcp`, inclus dans la CLI) | le dossier sur votre ordinateur, des dépôts, des modèles | un lien que l'agent vous donne (code d'appareil), ou `FIGALA_TOKEN` |
| **Serveur MCP hébergé** (`https://mcp.figala.dev/mcp`) | des dépôts et des modèles ; il ne peut pas voir votre ordinateur | OAuth dans le navigateur, lorsque l'agent se connecte |
| **CLI seule** (`npx figala … --json`) | tout ce que permet le serveur local | comme pour le serveur local |

Les outils sont les mêmes sur les deux serveurs ([référence MCP](mcp.md)) ; les commandes figurent dans la [référence CLI](cli.md).

## Le serveur MCP local

Installez la CLI (Node.js 22 ou version ultérieure), puis ajoutez le serveur :

```bash
npm i -g figala
```

Sans Node.js : `curl -fsSL https://figala.dev/install.sh | sh` (Linux et macOS ; sur Alpine et les autres systèmes musl,
exécutez d'abord `apk add libstdc++ libgcc`).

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

La même configuration dans un fichier d'espace de travail, `.vscode/mcp.json` :
`{ "servers": { "figala": { "type": "stdio", "command": "figala", "args": ["mcp"] } } }`.

<!-- /tabs -->

Vérification : demandez à l'agent d'appeler `whoami`. Si vous obtenez un résultat, la configuration fonctionne, même si personne n'est encore connecté.

## Le serveur MCP hébergé

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --transport http --scope user figala https://mcp.figala.dev/mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "url": "https://mcp.figala.dev/mcp", "auth": { "CLIENT_ID": "<the Cursor client id from figala.dev/agents.md>" } } } }
```

Cursor utilise un client enregistré à l'avance ; son identifiant figure dans `https://figala.dev/agents.md`.

#### VS Code

```json .vscode/mcp.json
{ "servers": { "figala": { "type": "http", "url": "https://mcp.figala.dev/mcp" } } }
```

#### claude.ai

```text
Settings → Connectors → Add custom connector → https://mcp.figala.dev/mcp
```

<!-- /tabs -->

Lorsque l'agent se connecte, le navigateur vous demande de vous connecter et de choisir l'organisation et le niveau d'accès : `read`,
`deploy` ou `admin` (`admin` inclut `deploy`, `deploy` inclut `read`). Le jeton ne fonctionne que dans cette organisation.
Un outil qui requiert un niveau plus élevé échoue avec `auth.insufficient_scope` ; reconnectez-vous et choisissez un niveau plus élevé.

## Le plugin et ses skills

Le plugin ajoute le serveur MCP hébergé et six Agent Skills qui enseignent à l'agent les étapes à suivre (déploiement, récupération,
débogage, Postgres, WordPress). Demandez avant de l'installer.

| Agent | Installation |
|---|---|
| Claude Code | `/plugin install figala --marketplace getfigala/agent` |
| OpenAI Codex | `codex plugin marketplace add getfigala/agent`, puis `codex plugin add figala@figala` |
| GitHub Copilot CLI | `copilot plugin install getfigala/agent` |
| tout autre agent | `npx skills add getfigala/agent` (les skills uniquement ; il déploie avec la CLI) |

Ces mêmes skills figurent dans `https://figala.dev/.well-known/agent-skills/index.json`.

## Tout autre agent

Donnez-lui une seule ligne :

<!-- prompt -->

> Lisez https://figala.dev/agents.md et déployez cette application sur Figala.

<!-- /prompt -->

`agents.md` indique à l'agent comment se configurer, se connecter, déployer une application avec une base de données et l'exploiter. L'agent
exécute `npx figala@latest <command> --json` : du JSON sur stdout, aucune question interactive, et un code de sortie qui indique la marche à suivre (`3` :
connexion requise, le lien figure dans la sortie).

## Ce que vous seul pouvez faire

Un agent fait presque tout lui-même. Quatre étapes passent par des liens qu'il vous donne :

- **une offre payante** (`checkout_url`), lorsqu'un projet a besoin de son propre domaine, d'une application qui ne se met jamais en veille ou de dépasser les
  limites gratuites ; un agent ne gère jamais l'argent ;
- **connecter GitHub** (`github_connect_url`) : installer la GitHub App Figala Deploy sur le dépôt ;
- **récupérer une application** déployée avant la connexion (`claim_url`) ;
- **les enregistrements DNS** de votre propre domaine, chez votre fournisseur DNS.

La suppression d'un projet et le changement d'offre se font dans le tableau de bord ou la CLI, jamais avec un outil MCP. Les étapes destructives
(rollback, mise à l'échelle à 0) vous demandent d'abord votre accord.

## En CI

Créez un jeton d'API dans le tableau de bord (`fgl_…`, une seule organisation, portée `read`, `deploy` ou `admin`, durée d'un an au maximum)
et définissez-le comme `FIGALA_TOKEN`. La CLI et le serveur MCP local le lisent ; il n'est jamais stocké. Il ne fonctionne pas sur le
serveur MCP hébergé.

```yaml .github/workflows/deploy.yml
- run: npx figala@latest deploy --project my-app --json
  env:
    FIGALA_TOKEN: ${{ secrets.FIGALA_TOKEN }}
```

Avec un dépôt connecté, ce n'est pas nécessaire : chaque push sur la branche déclenche un déploiement.
