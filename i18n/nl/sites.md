---
description: Figala Sites is WordPress dat je AI-agent bouwt en draait: een site starten, de WordPress-tool, plugins, de edge-cache, e-mail, backups en ongedaan maken, en de limieten.
nav: Figala Sites (WordPress)
updated: 2026-11-20
source: sites.md
source_hash: 451f30af383abb59
translation: machine
---
# Figala Sites

Figala Sites is WordPress dat je AI-agent voor je bouwt en draait. Je beschrijft de site die je wilt; de agent installeert
WordPress, kiest een thema, maakt de pagina's en het menu, voegt de plugins toe en houdt de site draaiende, via de Figala MCP-server.
Voor elke wijziging maakt hij een backup, en met één verzoek maak je de wijziging ongedaan.

Het is je eigen WordPress-installatie, op het Pro-abonnement of in een Studio- of Agency-pool. Het bijwerken van WordPress, de thema's en de
plugins is jouw verantwoordelijkheid; kleine WordPress-releases en updates van plugins en thema's worden automatisch geïnstalleerd.

## Een site starten

Vraag je agent:

<!-- prompt -->

> Maak een WordPress-site op Figala voor een kleine bakkerij in Wenen: een homepage, een menupagina met prijzen, openingstijden en
> een contactformulier.

<!-- /prompt -->

Of start de site zelf:

```bash
figala templates deploy wordpress
```

Wat je krijgt, in ongeveer 85 seconden:

- **WordPress** uit de officiële image, met de uploads, thema's en plugins op een volume;
- **MariaDB**, met een dagelijkse backup;
- **een echte cron**: de geplande taken van WordPress draaien elke 5 minuten, ook zonder bezoekers;
- **e-mail** via [app-e-mail](email.md): wachtwoordresets en formulierberichten worden vanaf je domein verstuurd;
- **de edge-cache** voor bezoekers die niet zijn ingelogd (zie hieronder);
- **privé tot de installatie klaar is**: tot de installer is doorlopen, kunnen alleen de leden van je organisatie het adres openen.
  Maak het daarna openbaar met `figala protection off` (of vraag het de agent).

## De WordPress-tool

De agent werkt met WP-CLI, de officiële commandline van WordPress, via één MCP-tool, `wordpress`, of via de CLI:

```bash
figala wp -- plugin install contact-form-7 --activate
figala wp -- post create --post_type=page --post_title=Menu --post_status=publish
figala wp -- option update blogname "Bäckerei Hofer"
```

Elke aanroep draait in een eenmalige job met de eigen bestanden en database van de site, als de gebruiker van de webserver. Elk WP-CLI-commando
werkt, ook de eigen commando's van plugins, behalve de commando's die willekeurige code kunnen uitvoeren of secrets kunnen lezen: `eval`, `eval-file`,
`shell`, `db`, `config`, `cli`, `package`, `server`, en `--exec`, `--require`. Wachtwoordhashes en sessietokens
worden niet getoond.

**Plugins** van wordpress.org worden eerst gecontroleerd aan de hand van de plugindirectory: een gesloten of onbekende plugin wordt niet
geïnstalleerd, en voor een plugin die al twee jaar geen update heeft gehad, krijg je een waarschuwing. Een plugin van een URL of een ZIP vereist je
bevestiging (`--yes` in de CLI).

## Backups en ongedaan maken

Voor elk commando dat de site wijzigt, maakt de tool een backup (de databasetabellen, de plugins en de thema's; de
laatste tien worden bewaard). Als er iets misging:

```bash
figala wp -- figala backups                 # the backups, newest first
figala wp --yes -- figala restore --last    # back to the state before the last change
```

Bij het terugzetten wordt eerst een backup van de huidige staat gemaakt, zodat ook dat ongedaan kan worden gemaakt. De agent vraagt het je voordat hij een backup terugzet. Uploads
staan op het volume en vallen niet onder deze backups; van het volume wordt elk uur een eigen backup gemaakt.

## De edge-cache

Pagina's voor bezoekers die niet zijn ingelogd worden gecachet op de edge van Cloudflare, dicht bij de bezoeker:

| Gemeten op 2026-11-19 | Vanaf de edge | Vanaf de server |
|---|---|---|
| Homepage | 72-112 ms | 252 ms |
| Een bericht | 23-25 ms | 126-135 ms |

Ingelogde gebruikers, het beheergedeelte, de winkelwagen en de checkout komen altijd van de server. Wanneer een bericht, een pagina of een menu wordt
opgeslagen, worden de pagina's van de site uit de edge verwijderd; de nieuwe versie was binnen 4 seconden zichtbaar. Op je eigen domein werkt de
cache op dezelfde manier. Herhaalde pogingen op `wp-login.php` en `xmlrpc.php` worden op de edge vertraagd.

## Standaardinstellingen voor beveiliging

- XML-RPC staat uit en de bestandseditor in het beheergedeelte is uitgeschakeld.
- WP-CLI, de backups en de plugin van Figala staan in `wp-content/figala`, een map die de webserver niet uitlevert.
- Updates van plugins en thema's worden automatisch geïnstalleerd.

## Limieten

- Een pagina die niet in de cache staat (ingelogde gebruikers, de winkelwagen van een webshop) komt van WordPress zelf, met 512 MB geheugen en 10
  webserver-workers: 126-257 ms voor een kleine site, meer met zware plugins. Een objectcache maakte een kleine site in onze meting trager (147 → 194 ms), daarom
  is die niet ingesteld.
- Een request mag maximaal 125 seconden duren en een upload maximaal 100 MB groot zijn.
- Een grote wijziging eerst uitproberen op een kopie van de site is nog niet mogelijk; de backup voor elke wijziging is het
  vangnet.
