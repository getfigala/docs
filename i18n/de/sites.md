---
description: Figala Sites ist WordPress, das Ihr KI-Agent aufbaut und betreibt: eine Website starten, das WordPress-Tool, Plugins, der Edge-Cache, E-Mail, Backups und Rückgängigmachen sowie die Limits.
nav: Figala Sites (WordPress)
updated: 2026-11-20
source: sites.md
source_hash: 451f30af383abb59
translation: machine
---
# Figala Sites

Figala Sites ist WordPress, das Ihr KI-Agent für Sie aufbaut und betreibt. Sie beschreiben die gewünschte Website; der Agent
installiert WordPress, wählt ein Theme, legt die Seiten und das Menü an, fügt die Plugins hinzu und hält die Website in Betrieb,
über den Figala-MCP-Server. Vor jeder Änderung erstellt er ein Backup, und eine einzige Anfrage macht die Änderung rückgängig.

Es ist Ihre eigene WordPress-Installation, im Tarif Pro oder in einem Studio- oder Agency-Pool. Die Aktualisierung von WordPress,
den Themes und den Plugins liegt bei Ihnen; Minor-Versionen von WordPress sowie Plugin- und Theme-Updates werden automatisch installiert.

## Eine Website starten

Bitten Sie Ihren Agenten:

<!-- prompt -->

> Erstelle auf Figala eine WordPress-Website für eine kleine Bäckerei in Wien: eine Startseite, eine Angebotsseite mit Preisen,
> Öffnungszeiten und ein Kontaktformular.

<!-- /prompt -->

Oder starten Sie sie selbst:

```bash
figala templates deploy wordpress
```

Das erhalten Sie, in etwa 85 Sekunden:

- **WordPress** aus dem offiziellen Image, mit den Uploads, Themes und Plugins auf einem Volume;
- **MariaDB** mit einem täglichen Backup;
- **einen echten Cron**: Die geplanten Aufgaben von WordPress laufen alle 5 Minuten, auch ohne Besucher;
- **E-Mail** über [App-E-Mail](email.md): Passwort-Zurücksetzungen und Formularnachrichten werden von Ihrer Domain aus versendet;
- **den Edge-Cache** für Besucher, die nicht angemeldet sind (siehe unten);
- **privat bis zur Einrichtung**: Bis der Installer gelaufen ist, können nur die Mitglieder Ihrer Organisation die Adresse öffnen.
  Danach machen Sie die Website mit `figala protection off` öffentlich (oder bitten den Agenten darum).

## Das WordPress-Tool

Der Agent arbeitet mit WP-CLI, der offiziellen Kommandozeile von WordPress, über ein einziges MCP-Tool, `wordpress`, oder über die CLI:

```bash
figala wp -- plugin install contact-form-7 --activate
figala wp -- post create --post_type=page --post_title=Menu --post_status=publish
figala wp -- option update blogname "Bäckerei Hofer"
```

Jeder Aufruf läuft in einem einmaligen Job mit den eigenen Dateien und der Datenbank der Website, als Benutzer des Webservers.
Jeder WP-CLI-Befehl funktioniert, auch die eigenen Befehle von Plugins, außer denen, die beliebigen Code ausführen oder Secrets
lesen könnten: `eval`, `eval-file`, `shell`, `db`, `config`, `cli`, `package`, `server` sowie `--exec`, `--require`.
Passwort-Hashes und Session-Tokens werden nicht angezeigt.

**Plugins** von wordpress.org werden zuerst mit dem Plugin-Verzeichnis abgeglichen: Ein geschlossenes oder unbekanntes Plugin
wird nicht installiert, und für eines, das seit zwei Jahren kein Update erhalten hat, gibt es eine Warnung. Ein Plugin von einer
URL oder aus einem ZIP-Archiv erfordert Ihre Bestätigung (`--yes` in der CLI).

## Backups und Rückgängigmachen

Vor jedem Befehl, der die Website ändert, sichert das Tool sie (die Datenbanktabellen, die Plugins und die Themes; die letzten
zehn Backups werden aufbewahrt). Wenn etwas schiefgegangen ist:

```bash
figala wp -- figala backups                 # the backups, newest first
figala wp --yes -- figala restore --last    # back to the state before the last change
```

Eine Wiederherstellung sichert zuerst den aktuellen Zustand, sodass auch sie rückgängig gemacht werden kann. Der Agent fragt Sie,
bevor er wiederherstellt. Uploads liegen auf dem Volume und sind nicht Teil dieser Backups; das Volume hat ein eigenes stündliches Backup.

## Der Edge-Cache

Seiten für Besucher, die nicht angemeldet sind, werden an der Edge von Cloudflare zwischengespeichert, in der Nähe des Besuchers:

| Gemessen am 2026-11-19 | Von der Edge | Vom Server |
|---|---|---|
| Startseite | 72-112 ms | 252 ms |
| Ein Beitrag | 23-25 ms | 126-135 ms |

Angemeldete Benutzer, der Admin-Bereich, der Warenkorb und der Checkout werden immer vom Server bedient. Wenn ein Beitrag, eine
Seite oder ein Menü gespeichert wird, werden die Seiten der Website aus dem Edge-Cache entfernt; die neue Version war innerhalb von
4 Sekunden sichtbar. Auf Ihrer eigenen Domain funktioniert der Cache genauso. Wiederholte Versuche auf `wp-login.php` und
`xmlrpc.php` werden an der Edge ausgebremst.

## Standardeinstellungen zur Sicherheit

- XML-RPC ist deaktiviert, und der Dateieditor im Admin-Bereich ist abgeschaltet.
- WP-CLI, die Backups und das Plugin von Figala liegen in `wp-content/figala`, das der Webserver nicht ausliefert.
- Plugin- und Theme-Updates werden automatisch installiert.

## Limits

- Eine Seite, die nicht zwischengespeichert ist (angemeldete Benutzer, der Warenkorb eines Shops), kommt von WordPress selbst,
  mit 512 MB Arbeitsspeicher und 10 Webserver-Workern: 126-257 ms für eine kleine Website, mehr mit umfangreichen Plugins. Ein
  Objekt-Cache hat eine kleine Website in unserer Messung langsamer gemacht (147 → 194 ms), daher ist er nicht eingerichtet.
- Eine Anfrage darf höchstens 125 Sekunden dauern und ein Upload höchstens 100 MB groß sein.
- Eine größere Änderung zuerst an einer Kopie der Website auszuprobieren, ist noch nicht möglich; das Backup vor jeder Änderung
  ist das Sicherheitsnetz.
