---
description: Eine eigene Domain mit einer Figala-App verbinden: die DNS-Einträge, wie Sie sie bei Ihrem DNS-Anbieter setzen, die Apex-Domain, der Umzug einer live geschalteten Domain ohne Ausfallzeit und die Schritte je DNS-Anbieter (Cloudflare, INWX, Rackhost und andere).
nav: Eigene Domains
updated: 2026-12-24
source: domains.md
source_hash: e3be45c21f4fcc17
translation: machine
---
# Eigene Domains

Jede App hat eine Adresse unter `figala.app`. Um sie unter Ihrer eigenen Domain auszuliefern, fügen Sie die Domain hinzu und setzen zwei Einträge bei Ihrem
DNS-Anbieter. Figala stellt das Zertifikat aus und erneuert es; Ihre DNS-Zone verwalten Sie selbst, wir sagen Ihnen nur, was Sie
setzen müssen.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

Die Ausgabe nennt Ihren DNS-Anbieter und verlinkt auf dessen DNS-Seite. Mit MCP: `add_domain`, dann `domain_status`. In `figala.toml`: `domains = ["www.example.com"]` beim Service.

## Die Einträge

| Typ | Name | Wert | Zweck |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (aus der Ausgabe) | weist nach, dass die Domain Ihnen gehört |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (das Ziel des Projekts, aus der Ausgabe) | leitet den Traffic zu Figala |

Figala prüft die Einträge jede Minute mit drei öffentlichen Resolvern, danach seltener. Wenn beide stimmen, wird das
Zertifikat ausgestellt und die Domain geht live; bei einem DNS-Anbieter, der schnell veröffentlicht, dauerte es 3 Minuten vom
CNAME bis zu HTTPS (2026-11-06). Wenn etwas nicht stimmt, zeigt `figala domains status`, welcher Eintrag betroffen ist und was DNS
stattdessen liefert.

- Entfernen Sie einen alten `A`- oder `AAAA`-Eintrag auf demselben Namen. Ein `CAA`-Eintrag muss `letsencrypt.org`,
  `pki.goog`, `ssl.com` oder `digicert.com` zulassen; andernfalls kann kein Zertifikat ausgestellt werden, und der Status weist darauf hin.
- Ein übrig gebliebener TXT-Eintrag `_acme-challenge` von einem früheren Hoster kann das Zertifikat blockieren; löschen Sie ihn.
- Die Mail-Einträge (MX, SPF, DKIM, DMARC) bleiben unberührt.

## Die Einträge bei Ihrem Anbieter setzen

Figala fragt die Nameserver der Domain ab und erkennt daran 35 DNS-Anbieter. Die Seite der Domain im Panel,
`figala domains add` und `add_domain` liefern dann:

- den Namen des Anbieters und einen Link zu der Seite, auf der dessen Kunden DNS-Einträge bearbeiten;
- die Namen der Einträge so, wie DNS-Editoren sie verlangen, ohne die Domain (`www` und `_figala.www`; `@` ist die Domain
  selbst);
- die Besonderheiten bei diesem Anbieter, zum Beispiel, dass er am Ende eines `CNAME`-Werts einen Punkt verlangt.

### Mit einem Klick

[Domain Connect](https://www.domainconnect.org/) ist ein offener Standard, den Cloudflare, GoDaddy, IONOS, Vercel und andere
Anbieter unterstützen. Wenn der Anbieter die Vorlage von Figala freigegeben hat, führt eine Schaltfläche Sie auf die eigene Seite des Anbieters. Dort
melden Sie sich an, sehen die Einträge und bestätigen sie. Figala sieht Ihr Passwort nie, erhält keinen Zugriff auf Ihre DNS-Zone und
kann darin später nichts ändern. Der Link ist signiert, und der Anbieter prüft die Signatur gegen den öffentlichen Schlüssel im
eigenen DNS von Figala.

> [!NOTE]
> Die Vorlagen von Figala sind fertig und noch bei keinem Anbieter live (24. Dezember 2026): Jeder Anbieter prüft sie zuerst.
> Bis ein Anbieter sie hat, erscheinen stattdessen der Link zu seiner DNS-Seite und die Einträge. Figala fragt jedes Mal beim Anbieter
> nach, sodass die Schaltfläche von selbst erscheint, sobald die Vorlage dort live ist.

Der eine Klick gilt für Subdomains, einschließlich `www`. Die Apex-Domain und ein Umzug mit `--migration` erfordern die folgenden Schritte.

## Die Apex-Domain (example.com)

Die Wurzel einer Zone kann keinen CNAME haben, daher hängt die Apex-Domain davon ab, was Ihr DNS-Anbieter bietet. Figala erkennt den
Anbieter an den Nameservern und gibt die passenden Einträge aus.

| Ihr DNS-Anbieter | Einträge |
|---|---|
| hat ALIAS oder CNAME-Flattening (Cloudflare, INWX, Namecheap, Gandi) | ein `ALIAS` (oder ein per Flattening aufgelöster `CNAME`) auf dasselbe Ziel, der TXT-Eintrag `_figala` und ein weiterer TXT-Eintrag, den die Ausgabe nennt |
| hat es nicht | zwei `A`-Einträge auf die Edge-Adressen von Figala: Der Modus `redirect` leitet `example.com` auf `www.example.com` weiter, der Modus `serve` liefert die App darauf aus |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Die Modi mit `A`-Einträgen sind noch nicht verfügbar. Bis dahin verwenden Sie `www.example.com` als Hauptadresse oder ziehen das
> DNS der Domain zu einem Anbieter mit ALIAS um (ein kostenloses Cloudflare-Konto genügt); die Mail-Einträge bleiben, wie sie sind.

## Eine live geschaltete Domain ohne Ausfallzeit umziehen

Wenn die Domain derzeit anderswo eine Website ausliefert, fügen Sie sie mit `--migration` hinzu. Figala gibt zuerst die TXT-Einträge aus und stellt das
Zertifikat aus, bevor Sie umschalten; den CNAME (oder ALIAS) ändern Sie zuletzt, und der neue Host antwortet ab der ersten Anfrage
mit einem gültigen Zertifikat.

```bash
figala domains add www.example.com --migration
```

## Je DNS-Anbieter

### Cloudflare

- Der `CNAME` kann über den Proxy laufen (orangefarbene Wolke). Dann liegt Ihre eigene Cloudflare-Zone vor der Edge von Figala, und einige
  Einstellungen Ihrer Zone (Cache, Regeln) greifen vor unseren.
- Die Apex-Domain funktioniert mit CNAME-Flattening: Fügen Sie `example.com` als `CNAME` hinzu.
- Gemessen am 2026-11-06 (ein Konto): live mit HTTPS in 150 Sekunden.

### INWX

- Die Apex-Domain verwendet einen `ALIAS`-Eintrag zusammen mit dem zusätzlichen TXT-Eintrag, den die Ausgabe aufführt; ohne diesen TXT-Eintrag ging die
  Domain nicht live, mit ihm in weniger als 2 Minuten (2026-11-06).
- MX- und SPF-Einträge auf der Apex-Domain bleiben neben dem ALIAS bestehen.
- Die „URL-Weiterleitung“ von INWX antwortet nur über `http`: `https://example.com` würde sich nicht öffnen, daher verwendet Figala sie nicht.

### Rackhost

- Nameserver `ns1-4.dns24.hu`. Fügen Sie den `CNAME` und den `TXT` für eine Subdomain im DNS-Editor hinzu; gemessen am
  2026-11-06: live mit HTTPS in 373 Sekunden.
- Die Apex-Domain: Rackhost hat kein ALIAS, verwenden Sie daher `www` oder ziehen Sie das DNS um (siehe den Hinweis oben).

### Andere Anbieter

Der `CNAME` und der `TXT` funktionieren bei jedem Anbieter. Die meisten Editoren verlangen den Namen ohne die Domain (`www` und
`_figala.www`), und die Ausgabe gibt ihn so an; `figala domains status` zeigt, was DNS antwortet, sodass Sie sehen, ob
der Eintrag auf dem richtigen Namen gelandet ist.

## Limits

- Eigene Domains sind in den kostenpflichtigen Tarifen enthalten: Pro 1 (mehr mit dem Add-on „+1 Domain“), Business 5; der kostenlose Tarif enthält keine,
  seine App liegt unter `<name>.figala.app`. Eine Domain zählt mit ihrem `www` und ihren anderen Subdomains als eine.
- Eine Domain gehört zu einem Projekt. Nach dem Entfernen bleibt sie 30 Tage lang für Ihre Organisation reserviert, damit niemand sonst sie
  in der Zwischenzeit für sich beanspruchen kann.
- Eine Domain beim Bereitstellen vor der Anmeldung hinzuzufügen ist nicht möglich: Übernehmen Sie zuerst die App ([Bereitstellen vor der Anmeldung](claim.md)).
