---
description: Eine mit Lovable erstellte App selbst hosten: was Sie aus Lovable mitnehmen können, was sich bei den älteren Apps mit React und Vite und den neueren Apps mit TanStack Start ändert und was mit Supabase geschieht.
nav: Eine Lovable-App hosten
updated: 2026-12-23
source: choose/lovable-app-hosting.md
source_hash: ad51219a6db8969e
translation: machine
---
# Eine mit Lovable erstellte App selbst hosten

**Kurze Antwort.** Der Code und die Daten einer Lovable-App gehören Ihnen, und Lovable dokumentiert, wie Sie beides anderswo betreiben. Synchronisieren Sie das Projekt
zuerst mit GitHub. Eine ältere App mit React und Vite ist ein Ordner mit statischen Dateien, den jeder statische Host ausliefert; eine neuere App mit TanStack Start
braucht einen Host, der Node ausführt. Die Frage, die Arbeit macht, ist das Backend: Supabase behalten oder die Tabellen in ein einfaches Postgres verschieben
und einen kleinen Server davorsetzen. Ein Agent kann beides auf einen einzigen Satz hin erledigen.

Diese Seite wurde von Figala verfasst. Die Angaben zu Lovable stammen aus dessen Dokumentation, gelesen am 23. Dezember 2026 und aufgeführt
unter [Quellen](sources.md#host-a-lovable-app).

## Welche Art von App Sie haben

| | Ältere Apps | Neuere Apps |
|---|---|---|
| Framework | React mit Vite | TanStack Start |
| Der Build ergibt | statische Dateien in `dist/` | einen Server und statische Dateien |
| Lauffähig auf | jedem statischen Host oder CDN | einem Host, der einen Node-Server oder einen Container ausführt |
| Woran Sie es erkennen | `package.json` enthält `vite` und kein `@tanstack/react-start` | `package.json` enthält `@tanstack/react-start` |

## Zwei Wege für den Umzug

**Nur die App.** Supabase oder das integrierte Backend von Lovable bleibt, wo es ist. Sie ziehen das Hosting, die Domain und die Deployments um.
Das geht schnell: Der Build braucht dieselben `VITE_`-Variablen wie zuvor.

**Die App und die Daten.** Die Tabellen kommen in ein Postgres, das Sie kontrollieren, und die App liest sie über ihren eigenen Server. Das ist mehr Arbeit,
weil der Browser in vielen Lovable-Apps direkt mit Supabase kommuniziert. Diese Teile sind zu ersetzen:

| In der Lovable-App | Ohne Supabase |
|---|---|
| `supabase.from("todos").select()` im Browser | eine Route Ihres Servers, die die Abfrage ausführt |
| Row-Level Security als einziger Schutz | eine Prüfung des angemeldeten Benutzers in dieser Route |
| Supabase Auth | eine Login-Bibliothek in Ihrer App, zum Beispiel Better Auth |
| Supabase Storage | Dateispeicher mit einem S3-Client |
| Edge Functions | Routen des Servers |
| `supabase/migrations` | dasselbe SQL, ohne die Teile mit `auth.` und `storage.` |

Wenn Ihre App Auth, Storage, Realtime und Edge Functions zusammen verwendet, ist es weniger Arbeit, bei Supabase zu bleiben, und es ist ein gutes
Produkt. Ziehen Sie die Daten um, wenn Sie nur die Tabellen brauchen oder wenn alles bei einem einzigen Anbieter in der EU liegen muss.

## Was es kostet

| | Preis pro Monat |
|---|---|
| **Figala** Free | 0 €: die App und ein Postgres mit täglichen Backups unter `<name>.figala.app`; die App schläft, wenn niemand sie besucht |
| **Figala** Pro | 12 € ohne MwSt.: Ihre eigene Domain, immer aktiv, Postgres mit Wiederherstellung auf jede beliebige Sekunde der letzten 14 Tage, E-Mail aus der App |
| **Ein statischer Host** für eine ältere App | oft kostenlos; das Backend kommt separat hinzu |

## Den Umzug einem Agenten überlassen

Klonen Sie das Repository, mit dem Lovable synchronisiert, öffnen Sie es in Claude Code, Cursor oder Codex und geben Sie dem Agenten eine dieser Anweisungen:

<!-- prompt -->

> Lies https://figala.dev/agents.md und bringe diese App auf Figala online. Lass Supabase, wie es ist.

<!-- /prompt -->

<!-- prompt -->

> Lies https://figala.dev/agents.md und bringe diese App auf Figala online. Verschiebe die Tabellen von Supabase in eine Postgres-Datenbank
> von Figala und sag mir, was sonst noch Supabase verwendet hat.

<!-- /prompt -->

Die zweite Anweisung haben wir viermal mit Claude Code gemessen, an einer kleinen To-do-App (React, Vite, eine Tabelle in `supabase/migrations`).
Jeder Durchlauf endete damit, dass die App online und die Tabelle im Postgres von Figala war. Es dauerte zwischen 8 und 14 Minuten, und der einzige Schritt für
einen Menschen war der Anmelde-Link. Der Agent schrieb einen kleinen Node-Server für die Dateien und die Abfragen und schrieb die Migration um.
Eine App mit Anmeldung und Datei-Uploads dauert länger, und Sie müssen sie testen.

## Von Hand

1. Verbinden Sie das Projekt in Lovable mit GitHub und klonen Sie das Repository.
2. Führen Sie es auf Ihrem Computer aus: `npm ci`, `npm run build`. Wenn das fehlschlägt, schlägt es auf jedem Host fehl.
3. Stellen Sie den Ordner bereit: `npx figala deploy`. Wir haben beide Arten am 23. Dezember 2026 ohne jede Konfiguration ausprobiert: Die Vite-App wurde
   gebaut und als statische Website ausgeliefert, die neue App mit TanStack Start lief auf ihrem eigenen Node-Server.
4. Setzen Sie die Variablen, die der Build braucht, `figala env set VITE_SUPABASE_URL=…`, und stellen Sie erneut bereit: Eine `VITE_`-Variable wird
   beim Build in die Dateien geschrieben.
5. Um die Daten mitzunehmen, kopieren Sie die Postgres-Datenbank wie unter [Von einer anderen Plattform migrieren](../migrate.md) beschrieben.
6. Fügen Sie in Supabase die neue Adresse zu den erlaubten Weiterleitungsadressen hinzu, sonst führt die Anmeldung zur alten Adresse zurück.
7. Wenn alles funktioniert, ziehen Sie [die Domain](../domains.md) um.

## Kann ich die App weiterhin in Lovable bearbeiten?

Ja, wenn Sie nur die App umgezogen haben: Lovable synchronisiert weiterhin mit GitHub, und Figala stellt jeden Push des verbundenen Repositorys bereit.
Wenn Sie Supabase ersetzt haben, arbeiten Sie mit einem Coding-Agenten weiter. Lovable würde neuen Code für sein eigenes Backend schreiben.

## Fragen

### Ist der `VITE_SUPABASE_ANON_KEY` ein Secret?

Nein, er ist dafür vorgesehen, im Browser zu stehen. Was die Daten schützt, ist Row-Level Security auf jeder Tabelle. Der Schlüssel `service_role` ist
ein Secret und darf niemals in einer `VITE_`-Variable stehen.

### Funktioniert das auch für Bolt und v0?

Dieselben Schritte funktionieren für ein Projekt mit einer `package.json`. Der Migrationsbericht von Figala sucht in Lovable-
und Bolt-Projekten nach dem Supabase-Client und in anderen nach den eigenen Paketen von Vercel.

### Müssen sich meine Benutzer neu registrieren?

Wenn Sie Supabase Auth behalten, nein. Wenn Sie es ersetzen, planen Sie die Umstellung: Passwort-Hashes lassen sich nur übernehmen, wenn die neue Bibliothek dasselbe
Format akzeptiert.
