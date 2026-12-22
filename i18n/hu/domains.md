---
description: Kösd be a saját domainedet egy Figala apphoz: a DNS-rekordok, a csupasz domain, élő domain átköltöztetése leállás nélkül, és a lépések DNS-szolgáltatónként (Cloudflare, INWX, Rackhost és mások).
nav: Saját domainek
updated: 2026-11-20
source: domains.md
source_hash: 27457ad34af0ae10
translation: machine
---
# Saját domainek

Minden appnak van egy címe a `figala.app` alatt. Ha a saját domaineden szeretnéd kiszolgálni, add hozzá a domaint, és
állíts be két rekordot a DNS-szolgáltatódnál. A Figala kiállítja és megújítja a tanúsítványt; a DNS-zónádat te magad
kezeled, mi csak megmondjuk, mit kell beállítanod.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

MCP-vel: `add_domain`, utána `domain_status`. A `figala.toml` fájlban: `domains = ["www.example.com"]` a szolgáltatásnál.

## A rekordok

| Típus | Név | Érték | Miért |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (a kimenetből) | igazolja, hogy a domain a tiéd |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (a projekt célcíme, a kimenetből) | a forgalmat a Figalához irányítja |

A Figala percenként ellenőrzi a rekordokat három nyilvános resolverrel, aztán ritkábban. Ha mindkettő helyes, kiállítja
a tanúsítványt, és a domain élő lesz; egy gyorsan publikáló DNS-szolgáltatónál 3 perc telt el a CNAME-től a HTTPS-ig
(2026-11-06). Ha valami nem stimmel, a `figala domains status` megmondja, melyik rekordról van szó, és mit mutat helyette
a DNS.

- Töröld az ugyanazon a néven lévő régi `A` vagy `AAAA` rekordot. Egy `CAA` rekordnak engedélyeznie kell a
  `letsencrypt.org`, `pki.goog`, `ssl.com` vagy `digicert.com` valamelyikét; különben nem lehet tanúsítványt kiállítani, és ezt a státusz jelzi is.
- Egy korábbi tárhelyről ottmaradt `_acme-challenge` TXT rekord blokkolhatja a tanúsítványt; töröld.
- A levelezési rekordokat (MX, SPF, DKIM, DMARC) ez nem érinti.

## A csupasz domain (example.com)

Egy zóna gyökerén nem lehet CNAME, ezért a csupasz domain beállítása attól függ, mit kínál a DNS-szolgáltatód. A Figala
a névszerverekből felismeri a szolgáltatót, és a hozzá illő rekordokat adja meg.

| A DNS-szolgáltatód | Rekordok |
|---|---|
| ismeri az ALIAS-t vagy a CNAME-lapítást (Cloudflare, INWX, Namecheap, Gandi) | egy `ALIAS` (vagy lapított `CNAME`) ugyanarra a célcímre, a `_figala` TXT, és egy további TXT, amelyet a kimenet megad |
| nem ismeri | két `A` rekord a Figala peremének címeire: `redirect` módban az `example.com` a `www.example.com` címre irányít át, `serve` módban az app rajta érhető el |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Az `A`-rekordos módok még nem érhetők el. Addig használd a `www.example.com` címet fő címként, vagy vidd át a
> domain DNS-ét egy ALIAS-t ismerő szolgáltatóhoz (egy ingyenes Cloudflare-fiók is megfelel); a levelezési rekordok változatlanok maradnak.

## Élő domain átköltöztetése leállás nélkül

Ha a domain jelenleg máshol szolgál ki egy oldalt, add hozzá a `--migration` kapcsolóval. A Figala először a TXT
rekordokat adja meg, és még az átállás előtt kiállítja a tanúsítványt; a CNAME-et (vagy ALIAS-t) utoljára módosítod, és
az új kiszolgáló már az első kéréstől érvényes tanúsítvánnyal válaszol.

```bash
figala domains add www.example.com --migration
```

## DNS-szolgáltatónként

### Cloudflare

- A `CNAME` lehet proxizott (narancssárga felhő). Ilyenkor a saját Cloudflare-zónád a Figala pereme előtt áll, és a
  zónád egyes beállításai (gyorsítótár, szabályok) a mieink előtt érvényesülnek.
- A csupasz domain CNAME-lapítással működik: vedd fel az `example.com` nevet `CNAME`-ként.
- Mérés 2026-11-06-án (egy fiókkal): HTTPS-sel 150 másodperc alatt élő lett.

### INWX

- A csupasz domain `ALIAS` rekordot használ, a kimenetben felsorolt további TXT rekorddal együtt; e TXT nélkül a
  domain nem lett élő, vele 2 percen belül igen (2026-11-06).
- A csupasz domainen lévő MX és SPF rekordok megmaradnak az ALIAS mellett.
- Az INWX „URL redirect” funkciója csak `http`-n válaszol: a `https://example.com` nem nyílna meg, ezért a Figala nem használja.

### Rackhost

- Névszerverek: `ns1-4.dns24.hu`. Aldomainhez vedd fel a `CNAME` és a `TXT` rekordot a DNS-szerkesztőben; mérés
  2026-11-06-án: HTTPS-sel 373 másodperc alatt élő lett.
- A csupasz domain: a Rackhostnál nincs ALIAS, ezért használd a `www` aldomaint, vagy költöztesd át a DNS-t (lásd a fenti megjegyzést).

### Más szolgáltatók

A `CNAME` és a `TXT` minden szolgáltatónál működik. Egyes szerkesztők a nevet a domain nélkül kérik (`www` és
`_figala.www`); a `figala domains status` megmutatja, mit válaszol a DNS, így látod, hogy a rekord a megfelelő névre
került-e.

## Korlátok

- Saját domaint a fizetős csomagok tartalmaznak: Pro 1 (a +1 domain kiegészítővel többet), Business 5; az ingyenes
  csomagban nincs, ott az app a `<name>.figala.app` címen él. Egy domain a `www` és a többi aldomainjével együtt egynek számít.
- Egy domain egy projekthez tartozik. Eltávolítás után 30 napig a szervezetednek fenntartjuk, hogy közben senki más ne
  foglalhassa le.
- Belépés előtti telepítés közben nem lehet domaint hozzáadni: előbb vedd át az appot ([Telepítés belépés előtt](claim.md)).
