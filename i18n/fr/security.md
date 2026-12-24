---
description: Comment signaler une vulnérabilité de sécurité dans Figala, la CLI ou le serveur MCP, ce que nous faisons du signalement, quelles versions de la CLI reçoivent des correctifs et où se trouve le SBOM.
updated: 2026-12-24
source: security.md
source_hash: fd108bbde9489132
translation: machine
---
# Sécurité

Si vous avez trouvé une vulnérabilité dans Figala, informez-nous en premier et laissez-nous le temps de la corriger. Cette page explique comment procéder et ce que
vous pouvez attendre de nous.

## Signaler une vulnérabilité

Écrivez à **support@figala.dev** avec « Security » dans l'objet. Indiquez :

- ce qui est affecté (figala.dev, le tableau de bord, l'API, une adresse sous `figala.app`, la CLI, le serveur MCP, le plugin
  pour agents) et la version, s'il s'agit de la CLI ;
- les étapes pour reproduire la vulnérabilité, et ce qu'un attaquant y gagne ;
- si vous en avez parlé à quelqu'un d'autre, et quand vous prévoyez de publier.

Merci de ne pas mettre les détails dans une issue GitHub publique.

| Nous | Délai |
|---|---|
| confirmons que le signalement est arrivé | 2 jours ouvrés |
| vous disons si nous pouvons reproduire le problème et quelle gravité nous lui attribuons | 10 jours ouvrés |
| corrigeons un problème de gravité critique ou élevée | aussi vite que possible, et nous vous communiquons la date |
| publions un avis de sécurité et vous créditons, si vous le souhaitez | quand le correctif est publié ; par défaut 90 jours après votre signalement au plus tard, plus tôt si la vulnérabilité est exploitée |

La même adresse figure dans [/.well-known/security.txt](https://figala.dev/.well-known/security.txt).

## Dans le périmètre

- figala.dev, le tableau de bord, l'API (`/v1`), le serveur MCP distant (`/mcp`), la connexion ;
- l'isolation entre les clients : atteindre l'application, la base de données, les fichiers, les logs ou le cache de build d'un autre client depuis votre propre
  projet est pour nous la catégorie de bugs la plus importante ;
- la CLI `figala` et son serveur MCP, le plugin pour agents et les skills ;
- les parties d'une application sous `figala.app` qui relèvent de la plateforme : le routage, TLS, le proxy de réveil, les pages d'erreur.

**Hors périmètre :** le code des applications que nos clients exécutent sur Figala. Si une application sous `figala.app` ou un domaine personnalisé est
vulnérable, informez son propriétaire ; si l'application ou le domaine sert au phishing ou à des logiciels malveillants, utilisez le [formulaire de signalement](https://figala.dev/report).

## Règles de test

Nous n'engagerons pas de poursuites contre des recherches menées de bonne foi qui respectent ces règles :

- utilisez uniquement votre propre compte et vos propres projets ; l'offre gratuite suffit pour presque tout ;
- arrêtez-vous dès que vous voyez des données qui ne sont pas les vôtres, ne les conservez pas et dites-nous ce que vous avez vu ;
- pas de déni de service, de tests de charge, de spam, d'ingénierie sociale ni d'attaques physiques ;
- pas d'analyse automatisée des adresses sous `figala.app` ni des domaines personnalisés : ils appartiennent à nos clients.

## La CLI : versions prises en charge et mises à jour

- Les correctifs de sécurité sont livrés dans une nouvelle version de la CLI. La dernière version est gratuite pour tous et fonctionne sur les mêmes systèmes que
  les précédentes ; nous corrigeons donc la dernière version et ne rétroportons pas les correctifs.
- Nous assurons les mises à jour de sécurité de la CLI pendant au moins cinq ans : au moins jusqu'en décembre 2031.
- L'option `--version` affiche votre version. Mettez à jour avec `npm install -g figala@latest`, `brew upgrade figala` ou le
  [script d'installation](https://figala.dev/install.sh).
- Les avis de sécurité sont publiés sur GitHub sous [getfigala/cli](https://github.com/getfigala/cli/security/advisories).

## Nomenclature logicielle (SBOM)

Chaque version de la CLI est accompagnée d'un SBOM au format CycloneDX : `dist/figala.cdx.json` dans le paquet npm, ainsi que
`figala.cdx.json` et `figala-binaries.cdx.json` avec la version publiée sur GitHub. Leurs sommes de contrôle se trouvent dans `SHA256SUMS`, qui
est accompagné d'une attestation de provenance du build.

## Comment nous protégeons vos données

Les mesures techniques et organisationnelles sont énumérées à l'annexe 1 de
l'[accord de traitement des données](https://figala.dev/legal/dpa). Ce qui sépare les clients les uns des autres, et ce que nous testons, avec la
date de la dernière exécution, se trouve sur [figala.dev/security](https://figala.dev/security). L'entreprise, chaque prestataire qui a accès à vos
données et ce qui manque encore sont présentés sur [figala.dev/trust](https://figala.dev/trust). Les secrets ont leur propre page :
[Comment les secrets sont traités](secrets.md). Le bac à sable et les limites réseau de vos applications se trouvent sur la [page des limites](limits.md).
