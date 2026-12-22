---
description: Comment signaler une vulnérabilité de sécurité dans Figala, la CLI ou le serveur MCP, ce que nous faisons du signalement, quelles versions de la CLI reçoivent des correctifs et où trouver la SBOM.
updated: 2026-12-16
source: security.md
source_hash: e219721715e27a66
translation: machine
---
# Sécurité

Si vous avez trouvé une vulnérabilité dans Figala, prévenez-nous d'abord et laissez-nous le temps de la corriger. Cette page explique comment procéder, et ce que vous pouvez
attendre de nous.

## Signaler une vulnérabilité

Écrivez à **support@figala.dev** avec « Security » dans l'objet. Indiquez :

- ce qui est concerné (figala.dev, le tableau de bord, l'API, une adresse sous `figala.app`, la CLI, le serveur MCP, le plugin
  d'agent) et la version, s'il s'agit de la CLI ;
- les étapes pour la reproduire, et ce qu'un attaquant peut obtenir ;
- si vous en avez informé quelqu'un d'autre, et quand vous prévoyez de publier.

Merci de ne pas publier les détails dans une issue GitHub publique.

| Nous | Délai |
|---|---|
| confirmons la réception du signalement | 2 jours ouvrés |
| vous indiquons si nous pouvons le reproduire et quelle gravité nous lui attribuons | 10 jours ouvrés |
| corrigeons un problème de gravité critique ou élevée | aussi vite que possible, en vous communiquant la date |
| publions un avis de sécurité en vous citant, si vous le souhaitez | à la publication du correctif ; par défaut au plus tard 90 jours après votre signalement, plus tôt si la faille est exploitée |

La même adresse figure dans [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Dans le périmètre

- figala.dev, le tableau de bord, l'API (`/v1`), le serveur MCP distant (`/mcp`), la connexion ;
- l'isolation entre clients : accéder à l'application, à la base de données, aux fichiers, aux journaux ou au cache de build d'un autre client depuis votre propre
  projet est pour nous la catégorie de bug la plus importante ;
- la CLI `figala` et son serveur MCP, le plugin d'agent et les skills ;
- les composants de la plateforme d'une application sous `figala.app` : le routage, TLS, le proxy de réveil, les pages d'erreur.

**Hors périmètre :** le code des applications que nos clients exécutent sur Figala. Si une application sous `figala.app` ou un domaine personnalisé est
vulnérable, prévenez son propriétaire ; si elle est utilisée pour de l'hameçonnage ou des logiciels malveillants, utilisez le [formulaire de signalement](https://figala.dev/report).

## Règles de test

Nous n'engagerons aucune action en justice contre des recherches menées de bonne foi qui respectent ces règles :

- utilisez uniquement votre propre compte et vos propres projets ; l'offre gratuite suffit pour presque tout ;
- arrêtez-vous dès que vous voyez des données qui ne sont pas les vôtres, ne les conservez pas, et dites-nous ce que vous avez vu ;
- pas de déni de service, de tests de charge, de spam, d'ingénierie sociale ni d'attaques physiques ;
- pas d'analyse automatisée des adresses sous `figala.app` ni des domaines personnalisés : ces adresses et domaines appartiennent à nos clients.

## La CLI : versions prises en charge et mises à jour

- Les correctifs de sécurité sont livrés dans une nouvelle version de la CLI. La dernière version est gratuite pour tous et fonctionne sur les mêmes systèmes que
  les précédentes ; nous corrigeons donc la dernière version, sans reporter les correctifs sur les versions antérieures.
- Nous fournissons des mises à jour de sécurité pour la CLI pendant au moins cinq ans : au moins jusqu'en décembre 2031.
- L'option `--version` affiche votre version. Mettez à jour avec `npm install -g figala@latest`, `brew upgrade figala` ou le
  [script d'installation](https://figala.dev/install.sh).
- Les avis de sécurité sont publiés sur GitHub sous [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Nomenclature logicielle (SBOM)

Chaque version de la CLI est accompagnée d'une SBOM au format CycloneDX : `dist/figala.cdx.json` dans le paquet npm, ainsi que
`figala.cdx.json` et `figala-binaries.cdx.json` joints à la release sur GitHub. Leurs sommes de contrôle se trouvent dans `SHA256SUMS`, qui
porte une attestation de provenance de build.

## Comment nous protégeons vos données

Les mesures techniques et organisationnelles figurent à l'annexe 1 du
[contrat de traitement des données](https://figala.dev/legal/dpa). Le bac à sable et les limites réseau de vos applications sont décrits sur la
[page des limites](limits.md).
