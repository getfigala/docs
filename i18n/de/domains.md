---
description: Verbinden Sie Ihre eigene Domain mit einer Figala-App: die DNS-Einträge, die Apex-Domain, der Umzug einer Live-Domain ohne Ausfallzeit und die Schritte je DNS-Anbieter (Cloudflare, INWX, Rackhost und andere).
nav: Eigene Domains
updated: 2026-11-20
source: domains.md
source_hash: 27457ad34af0ae10
translation: machine
---
# Eigene Domains

Jede App hat eine Adresse unter `figala.app`. Um sie unter Ihrer eigenen Domain auszuliefern, fügen Sie die Domain hinzu
und setzen zwei Einträge bei Ihrem DNS-Anbieter. Figala stellt das Zertifikat aus und erneuert es. Ihre DNS-Zone verwalten
Sie selbst, wir sagen Ihnen nur, was Sie eintragen müssen.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

Mit MCP: `add_domain`, dann `domain_status`. In `figala.toml`: `domains = ["www.example.com"]` beim Service.

## Die Einträge

| Typ | Name | Wert | Zweck |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (aus der Ausgabe) | belegt, dass die Domain Ihnen gehört |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (das Ziel des Projekts, aus der Ausgabe) | leitet den Traffic zu Figala |

Figala prüft die Einträge jede Minute über drei öffentliche Resolver, später seltener. Sobald beide stimmen, wird das
Zertifikat ausgestellt und die Domain geht live. Bei einem DNS-Anbieter, der schnell veröffentlicht, dauerte es vom
CNAME bis HTTPS 3 Minuten (2026-11-06). Wenn etwas nicht stimmt, zeigt `figala domains status`, welcher Eintrag betroffen
ist und was DNS stattdessen liefert.

- Entfernen Sie einen alten `A`- oder `AAAA`-Eintrag auf demselben Namen. Ein `CAA`-Eintrag muss eine der Stellen
  `letsencrypt.org`, `pki.goog`, `ssl.com` oder `digicert.com` zulassen. Sonst kann kein Zertifikat ausgestellt werden, und der Status weist darauf hin.
- Ein übrig gebliebener `_acme-challenge`-TXT-Eintrag eines früheren Hosters kann das Zertifikat blockieren. Löschen Sie ihn.
- Die Mail-Einträge (MX, SPF, DKIM, DMARC) bleiben unberührt.

## Die Apex-Domain (example.com)

Die Wurzel einer Zone kann keinen CNAME haben, daher hängt die Apex-Domain davon ab, was Ihr DNS-Anbieter bietet. Figala
erkennt den Anbieter an den Nameservern und nennt die passenden Einträge.

| Ihr DNS-Anbieter | Einträge |
|---|---|
| bietet ALIAS oder CNAME-Flattening (Cloudflare, INWX, Namecheap, Gandi) | ein `ALIAS` (bzw. ein `CNAME` mit Flattening) auf dasselbe Ziel, der `_figala`-TXT-Eintrag und ein weiterer TXT-Eintrag, den die Ausgabe nennt |
| bietet das nicht | zwei `A`-Einträge auf die Edge-Adressen von Figala: Der Modus `redirect` leitet `example.com` auf `www.example.com` weiter, der Modus `serve` liefert die App darauf aus |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Die Modi mit `A`-Einträgen sind noch nicht verfügbar. Bis dahin verwenden Sie `www.example.com` als Hauptadresse oder ziehen
> das DNS der Domain zu einem Anbieter mit ALIAS um (ein kostenloses Cloudflare-Konto genügt). Die Mail-Einträge bleiben, wie sie sind.

## Eine Live-Domain ohne Ausfallzeit umziehen

Wenn die Domain derzeit anderswo eine Website ausliefert, fügen Sie sie mit `--migration` hinzu. Figala nennt zuerst die
TXT-Einträge und stellt das Zertifikat aus, bevor Sie umschalten. Den CNAME (bzw. ALIAS) ändern Sie zuletzt, und der neue
Host antwortet ab der ersten Anfrage mit einem gültigen Zertifikat.

```bash
figala domains add www.example.com --migration
```

## Je DNS-Anbieter

### Cloudflare

- Der `CNAME` kann über den Proxy laufen (orange Wolke). Dann liegt Ihre eigene Cloudflare-Zone vor der Edge von Figala,
  und einige Einstellungen Ihrer Zone (Cache, Regeln) greifen vor unseren.
- Die Apex-Domain funktioniert mit CNAME-Flattening: Legen Sie `example.com` als `CNAME` an.
- Gemessen am 2026-11-06 (ein Konto): live mit HTTPS nach 150 Sekunden.

### INWX

- Die Apex-Domain verwendet einen `ALIAS`-Eintrag, zusammen mit dem zusätzlichen TXT-Eintrag, den die Ausgabe aufführt.
  Ohne diesen TXT-Eintrag ging die Domain nicht live, mit ihm in unter 2 Minuten (2026-11-06).
- MX- und SPF-Einträge auf der Apex-Domain bleiben neben dem ALIAS bestehen.
- Die INWX-„URL-Weiterleitung“ antwortet nur über `http`: `https://example.com` würde sich nicht öffnen, daher verwendet Figala sie nicht.

### Rackhost

- Nameserver `ns1-4.dns24.hu`. Legen Sie den `CNAME` und den `TXT` für eine Subdomain im DNS-Editor an. Gemessen am
  2026-11-06: live mit HTTPS nach 373 Sekunden.
- Die Apex-Domain: Rackhost bietet kein ALIAS. Verwenden Sie daher `www` oder ziehen Sie das DNS um (siehe den Hinweis oben).

### Andere Anbieter

Der `CNAME` und der `TXT` funktionieren bei jedem Anbieter. Manche Editoren erwarten den Namen ohne die Domain (`www` und
`_figala.www`). `figala domains status` zeigt, was DNS antwortet, so sehen Sie, ob der Eintrag auf dem richtigen
Namen gelandet ist.

## Limits

- Eigene Domains gibt es mit einem kostenpflichtigen Tarif: Pro 1 (mehr mit dem Add-on +1 Domain), Business 5. Der kostenlose
  Tarif hat keine, dort läuft die App unter `<name>.figala.app`. Eine Domain zählt zusammen mit ihrem `www` und ihren weiteren Subdomains als eine.
- Eine Domain gehört zu einem Projekt. Nach dem Entfernen bleibt sie 30 Tage für Ihre Organisation reserviert, damit
  niemand anderes sie in der Zwischenzeit beanspruchen kann.
- Eine Domain lässt sich beim Deployment vor der Anmeldung nicht hinzufügen: Übernehmen Sie zuerst die App ([Bereitstellen vor der Anmeldung](claim.md)).
