---
description: Pull-Request-Previews auf Figala: eine Umgebung mit eigener Adresse und Datenbank für jeden Pull Request, Schutz, Forks, Ruhezustand und die Limits.
nav: Previews
updated: 2026-11-20
source: previews.md
source_hash: c1aae4c9f2853b01
translation: machine
---
# Previews

Mit einem verbundenen GitHub-Repository erhält jeder Pull Request eine eigene Umgebung: die Services, die aus dem Head des
Pull Requests gebaut werden, mit eigener Adresse und, falls die Produktion eine Datenbank hat, einer eigenen leeren Datenbank. Wenn der
Pull Request geschlossen wird, werden die Preview und ihre Datenbank gelöscht. Previews gibt es in Pro, Business, Studio und Agency.

| Was | Wert |
|---|---|
| Name der Umgebung | `pr-<number>` |
| Adresse | `<service>--<project>--pr-<number>.figala.app` |
| Größe | 384 MB Arbeitsspeicher für die App, 128 MB für die Datenbank |
| Gleichzeitig aktiv | Pro 1 pro Projekt, Business 3; Studio 2 und Agency 5 für die gesamte Organisation |
| Ruhezustand | nach 24 Stunden ohne Anfrage; die erste Anfrage weckt sie auf |

Der Pull Request erhält einen Kommentar, der mit der Adresse und dem Status aktualisiert wird, einen Check und ein GitHub-Deployment.

## Konfiguration

```toml
[previews]
enabled = true
database = "empty"
protection = "figala-login"
```

- `database`: Die Datenbank der Preview startet leer (`empty`); führen Sie Ihre Migrationen und Ihr Seeding in `predeploy` aus.
  Produktionsdaten in eine Preview zu kopieren ist noch nicht möglich.
- `protection`: wer eine Preview öffnen kann. `none` (alle, die die Adresse kennen), `figala-login` (Mitglieder der Organisation,
  nach der Anmeldung) oder `password` (legen Sie das Passwort mit `figala previews protect <pr> password --stdin` fest, niemals in der
  Datei).

## Variablen

Eine Preview erhält die Variablen der Organisation, des Projekts und ihrer eigenen Umgebung, niemals die der Produktion.
Legen Sie Werte, die nur für eine Preview gelten, mit `--scope environment --env pr-12` fest, oder auf Projektebene für jede Preview.

## Pull Requests aus Forks

Aus einem Fork wird nichts gebaut, bis ein Owner oder Admin ihn freigibt: `figala previews approve <pr>`, das Tool `approve_preview`
(eine Person bestätigt) oder ein Kommentar `/figala approve` von einem GitHub-Konto, das mit einem solchen Benutzer verknüpft ist. Jeder neue Commit
erfordert eine neue Freigabe. Die Preview eines Forks erhält keine Secrets der Organisation oder des Projekts.

## Befehle

```bash
figala previews                 # the previews and their state
figala previews sleep 12        # asks first
figala previews wake 12
```

Mit MCP: `list_previews`, `sleep_environment`, `wake_environment`, `approve_preview`. Datenbanken von Previews werden nicht
gesichert.
