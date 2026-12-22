---
description: Alle Limits von Figala an einem Ort, ehrlich: die Edge, die Sandbox, Builds, Arbeitsspeicher, Datenbanken, Logs, E-Mail, Namen und was Figala nicht tut.
updated: 2026-12-08
source: limits.md
source_hash: b5a93828f936e12d
translation: machine
---
# Limits

Was Figala nicht kann, und die Zahlen, in die Ihre App passen muss. Die Limits, die mit dem Tarif wachsen, stehen auf der
[Preisseite](https://figala.dev/pricing.md); diese Seite listet die Limits auf, die überall gelten, und was Sie jeweils tun können.

## Anfragen (die Edge)

Jede Anfrage läuft über die Edge von Cloudflare und einen Cloudflare Tunnel zu den Servern in Nuremberg.

| Was | Limit | Was Sie tun können |
|---|---|---|
| Anfragetext | 100 MB | Laden Sie große Dateien mit einer vorsignierten URL direkt in den [Dateispeicher](storage.md#large-uploads) hoch. |
| Zeit bis zum ersten Byte der Antwort | 125 Sekunden | Streamen Sie die Antwort, oder verlagern Sie die Arbeit in einen [Job](cli.md#figala-job) oder einen Worker und fragen Sie das Ergebnis regelmäßig ab. |
| SSE und WebSocket | bleiben offen, aber senden Sie mindestens alle 30 Sekunden einen Heartbeat | Eine inaktive Verbindung wird von der Edge geschlossen. |
| Cookies unter `figala.app` | zwischen Apps nicht isoliert | `figala.app` steht noch nicht auf der Public Suffix List: Setzen Sie nie ein Cookie auf `figala.app` selbst, und verwenden Sie für eine App mit Anmeldung oder Zahlungen Ihre eigene Domain. |
| Die Adresse des Besuchers | `CF-Connecting-IP` | Der erste Eintrag von `X-Forwarded-For` wird vom Besucher geschrieben und kann gefälscht werden. |

## Die Sandbox

Apps und Builds laufen unter gVisor, einer Sandbox zwischen Ihrem Code und dem Kernel des Servers.

- **Kein rohes ICMP**: `ping` funktioniert aus einer App heraus nicht (eine Uptime-Prüfung über HTTP schon).
- **Kein Docker in der App**, keine privilegierten Container, keine Kernelmodule.
- **Ausgehende Verbindungen nur über IPv4**, und die Ports 25, 465 und 587 sind zum Internet hin geschlossen: Senden Sie E-Mails über
  [App-E-Mail](email.md) oder die HTTP-API eines Anbieters.
- **Der Arbeitsspeicher ist ein hartes Limit.** Wird er überschritten, wird die App neu gestartet (`deploy.oom`); die Rechnung wächst nie.
- **Images, die für musl (Alpine) gebaut sind, sind langsamer** unter gVisor als glibc-Images (Debian, Ubuntu): Bevorzugen Sie ein glibc-Basisimage.

## Builds

| Was | Limit |
|---|---|
| Maschine | 2 vCPU und 2 GiB Arbeitsspeicher pro Build; ein Build, der mehr braucht, schlägt mit `build.oom` fehl |
| Zeit | 15 Minuten (`build.timeout`) |
| Upload (`figala deploy`) | 100 MB gepackt, 1 GB entpackt, 100.000 Dateien |
| Ein Upload wartet | 24 Stunden auf seinen Build |
| Build-Minuten und gleichzeitige Builds | je nach Tarif |

Der Abhängigkeits-Cache beschleunigt den nächsten Build; der erste Build eines Projekts ist ein kalter Build.

## Services

- **Arbeitsspeicher** wird von den Services eines Projekts geteilt, gerechnet als Größe × Instanzen, im Rahmen des Tarifs (kostenlos 512 MB, Pro
  1 GB, Business 4 GB, zum Beispiel zwei Instanzen mit je 2 GB). Ein Service erhält `256mb`, `512mb`, `1gb`, `2gb` oder `4gb` (`size` in `figala.toml`).
- **0-10 Instanzen** pro Service (`replicas`). Ohne diese Angabe entscheidet der Tarif: Bei Business läuft in der Produktionsumgebung
  ein Web-, Static- oder Image-Service ohne Volume mit **2 Instanzen auf getrennten Maschinen**; alles andere läuft mit 1
  (Previews, Worker, Cronjobs, Services mit einem Volume, alle anderen Tarife). Mit `replicas = 1` läuft eine. Ein Service mit einem Volume
  hat eine Instanz, und eine neue Version ersetzt sie mit einer kurzen Unterbrechung.
- **Cron**-Zeitpläne haben fünf Felder, in UTC.
- **Einmalige Jobs**: höchstens drei gleichzeitig pro Projekt, jeder höchstens eine Stunde lang.
- **Eine Region**: Nuremberg, Deutschland. Es gibt keine zweite Region und keine Edge-Funktion.

## Daten

- **Eine Datenbank pro Umgebung** (Postgres; MariaDB und Valkey ab dem Pro-Tarif). Wiederherstellung zu einem Zeitpunkt gibt es
  nur für Postgres; MariaDB stellt den letzten täglichen Dump wieder her, Valkey den letzten stündlichen Snapshot.
- **Preview-Datenbanken** starten leer und werden nicht gesichert.
- **Fünf Buckets** pro Projekt.
- **Logs** werden 30 Tage aufbewahrt; im kostenlosen Tarif lässt sich der letzte Tag durchsuchen. Oberhalb des monatlichen Log-Volumens des Tarifs wird eine von zehn Zeilen aufbewahrt,
  bis der Monat endet; die App läuft weiter.

## E-Mail

Nur transaktional: keine Postfächer, keine Weiterleitung, keine Newsletter oder Massenmails. Ein Empfänger pro Nachricht, höchstens
10 MB und eine monatliche Anzahl je nach Tarif. [App-E-Mail](email.md#limits).

## Namen

- Der Name eines Projekts hat 3-24 Zeichen, der eines Service und einer Datenbank 1-20: `[a-z0-9-]`, beginnend mit einem Buchstaben, ohne
  `--`. Ein Name gilt in ganz Figala als vergeben, da er Teil der Adresse ist.
- Namen wie `www`, `api`, `app`, `admin`, `status`, `mail`, `docs` sind reserviert; ebenso jeder Service-Name, der
  mit `pg-` beginnt.

## Support

Für E-Mail-Support schreiben Sie an `support@figala.dev`, von der Adresse Ihres Figala-Kontos aus (daran wird der Tarif
erkannt). Pro, Studio und Agency erhalten innerhalb von 1 Geschäftstag eine Antwort, Business innerhalb von 4 Geschäftsstunden und mit Vorrang in der
Warteschlange. Geschäftszeiten sind Montag bis Freitag, 9:00-17:00 ungarischer Zeit (Europe/Budapest), außer an ungarischen Feiertagen;
ein Geschäftstag hat 8 Geschäftsstunden. Der kostenlose Tarif hat keinen E-Mail-Support: Hier helfen die Dokumentation und die Fehlererklärung
(`figala deploy` gibt sie aus, wenn ein Deployment fehlschlägt; mit MCP `explain_failure`). Kostenpflichtige Hilfe von Experten finden Sie im Dashboard, neben einem fehlgeschlagenen Deployment.

Auf der Seite eines fehlgeschlagenen Deployments kann das Dashboard außerdem ein KI-System fragen, warum es fehlgeschlagen ist. Es ist als KI gekennzeichnet, und das
Sprachmodell (Anthropic, in den Vereinigten Staaten) erhält das Ende der Logs des Deployments, die letzten 100 Zeilen ohne die Secrets Ihres
Projekts, und die regelbasierte Diagnose. Es antwortet in Ihrer Sprache und kann sich irren. Eine Antwort pro
Deployment, höchstens 10 im Monat pro Organisation ohne Abonnement und 50 mit einem; der Zähler wird am 1. des
Monats (UTC) zurückgesetzt. Agenten verwenden das regelbasierte `explain_failure`: Sie sind selbst Sprachmodelle.

## Was Figala nicht tut

GPUs und das Ausführen von KI-Modellen, Edge-Funktionen, Windows-Container, Postfächer und E-Mail-Weiterleitung, die Verwaltung Ihrer DNS-Zone
und Telefonsupport rund um die Uhr (24/7). Figala kauft noch keine Domains für Sie.
