---
description: Saját domain bekötése egy Figala-apphoz: a DNS-rekordok, a beállításuk a DNS-szolgáltatódnál, a csupasz domain, élő domain átköltöztetése leállás nélkül, és a lépések DNS-szolgáltatónként (Cloudflare, INWX, Rackhost és mások).
nav: Saját domainek
updated: 2026-12-24
source: domains.md
source_hash: e3be45c21f4fcc17
translation: machine
---
# Saját domainek

Minden appnak van címe a `figala.app` alatt. Ha a saját domaineden szeretnéd kiszolgálni, add hozzá a domaint, és állíts be két rekordot a
DNS-szolgáltatódnál. A tanúsítványt a Figala állítja ki és újítja meg; a DNS-zónádat te kezeled, mi csak megmondjuk, mit
állíts be.

```bash
figala domains add www.example.com      # prints the records to set
figala domains status www.example.com   # what DNS shows now, record by record
```

A kimenet megnevezi a DNS-szolgáltatódat, és linket ad a DNS-oldalához. MCP-vel: `add_domain`, majd `domain_status`. A `figala.toml` fájlban: `domains = ["www.example.com"]` a szolgáltatásnál.

## A rekordok

| Típus | Név | Érték | Miért |
|---|---|---|---|
| `TXT` | `_figala.www.example.com` | `figala-verify=…` (a kimenetből) | igazolja, hogy a domain a tiéd |
| `CNAME` | `www.example.com` | `p….cname.figala.app` (a projekt célcíme, a kimenetből) | a Figalára irányítja a forgalmat |

A Figala percenként ellenőrzi a rekordokat három nyilvános névfeloldóval, később ritkábban. Ha mindkettő helyes,
a tanúsítvány elkészül, és a domain élővé válik; egy gyorsan publikáló DNS-szolgáltatónál 3 perc telt el a
CNAME beállításától a HTTPS-ig (2026-11-06). Ha valami nem jó, a `figala domains status` megmondja, melyik rekorddal van gond, és mit mutat
helyette a DNS.

- Töröld az azonos néven lévő régi `A` vagy `AAAA` rekordot. A `CAA` rekordnak engedélyeznie kell a következők egyikét: `letsencrypt.org`,
  `pki.goog`, `ssl.com` vagy `digicert.com`; különben nem állítható ki tanúsítvány, és ezt az állapot is jelzi.
- Egy korábbi tárhelyről ott maradt `_acme-challenge` TXT rekord megakaszthatja a tanúsítvány kiállítását; töröld.
- A levelezés rekordjaihoz (MX, SPF, DKIM, DMARC) a Figala nem nyúl.

## A rekordok beállítása a szolgáltatódnál

A Figala lekérdezi a domain névszervereit, és ezek alapján 35 DNS-szolgáltatót ismer fel. A domain oldala a panelen,
a `figala domains add` és az `add_domain` ezután megadja:

- a szolgáltató nevét és egy linket arra az oldalra, ahol az ügyfelei a DNS-rekordokat szerkesztik;
- a rekordok nevét úgy, ahogy a DNS-szerkesztők kérik, a domain nélkül (`www` és `_figala.www`; a `@` maga a
  domain);
- az adott szolgáltató sajátosságait, például azt, hogy pont kell a `CNAME` érték végére.

### Egy kattintással

A [Domain Connect](https://www.domainconnect.org/) nyílt szabvány, amelyet a Cloudflare, a GoDaddy, az IONOS, a Vercel és más
szolgáltatók támogatnak. Ahol a szolgáltató jóváhagyta a Figala sablonját, egy gomb a szolgáltató saját oldalára visz. Ott
belépsz, megnézed a rekordokat, és jóváhagyod őket. A Figala soha nem látja a jelszavadat, nem kap hozzáférést a DNS-zónádhoz, és
később sem tud benne semmit módosítani. A link alá van írva, és a szolgáltató az aláírást a Figala saját DNS-ében lévő
nyilvános kulccsal ellenőrzi.

> [!NOTE]
> A Figala sablonjai elkészültek, de még egyik szolgáltatónál sem élnek (2026. december 24.): előbb minden szolgáltató átnézi őket.
> Amíg egy szolgáltatónál nincsenek fent, helyettük a DNS-oldalára mutató link és a rekordok jelennek meg. A Figala minden alkalommal megkérdezi a szolgáltatót,
> így a gomb magától megjelenik, amint a sablon ott él.

Az egykattintásos beállítás aldomainekre való, a `www`-t is beleértve. A csupasz domainhez és a `--migration` kapcsolóval végzett költöztetéshez az alábbi lépések kellenek.

## A csupasz domain (example.com)

Egy zóna gyökerén nem lehet CNAME, ezért a csupasz domain beállítása attól függ, mit kínál a DNS-szolgáltatód. A Figala a névszerverekből ismeri fel a
szolgáltatót, és a hozzá illő rekordokat adja meg.

| A DNS-szolgáltatód | Rekordok |
|---|---|
| tud ALIAS-t vagy CNAME flatteninget (Cloudflare, INWX, Namecheap, Gandi) | egy `ALIAS` (vagy flatteninggel feloldott `CNAME`) ugyanarra a célra, a `_figala` TXT, és még egy TXT, amelyet a kimenet ad meg |
| nem tud ilyet | két `A` rekord a Figala peremcímeire: a `redirect` mód az `example.com` címről a `www.example.com` címre irányít, a `serve` mód magán a csupasz domainen szolgálja ki az appot |

```bash
figala domains add example.com --apex-mode serve
figala domains mode example.com redirect
```

> [!NOTE]
> Az `A` rekordos módok még nem érhetők el. Amíg nem lesznek elérhetők, használd a `www.example.com` címet fő címként, vagy költöztesd a
> domain DNS-ét egy ALIAS-t támogató szolgáltatóhoz (egy ingyenes Cloudflare-fiók is megfelel); a levelezés rekordjai maradnak, ahogy vannak.

## Élő domain átköltöztetése leállás nélkül

Ha a domain most máshol szolgál ki egy webhelyet, a `--migration` kapcsolóval add hozzá. A Figala először a TXT rekordokat adja meg, és
még az átállás előtt kiállítja a tanúsítványt; a CNAME-et (vagy az ALIAS-t) utoljára módosítod, és az új tárhely már az első kéréstől
érvényes tanúsítvánnyal válaszol.

```bash
figala domains add www.example.com --migration
```

## DNS-szolgáltatónként

### Cloudflare

- A `CNAME` lehet proxyzott (narancssárga felhő). Ilyenkor a saját Cloudflare-zónád a Figala pereme előtt áll, és a
  zónád egyes beállításai (gyorsítótár, szabályok) a mieink előtt érvényesülnek.
- A csupasz domain CNAME flatteninggel működik: add hozzá az `example.com` nevet `CNAME` rekordként.
- 2026-11-06-án mérve (egy fiókkal): 150 másodperc alatt élt, HTTPS-sel.

### INWX

- A csupasz domainhez `ALIAS` rekord kell, a kimenetben felsorolt további TXT rekorddal együtt; a TXT nélkül a
  domain nem vált élővé, vele 2 percen belül igen (2026-11-06).
- A csupasz domain MX és SPF rekordjai megmaradnak az ALIAS mellett.
- Az INWX „URL redirect” funkciója csak `http`-n válaszol: a `https://example.com` nem nyílna meg, ezért a Figala nem használja.

### Rackhost

- Névszerverek: `ns1-4.dns24.hu`. Aldomainhez a DNS-szerkesztőben vedd fel a `CNAME` és a `TXT` rekordot;
  2026-11-06-án mérve: 373 másodperc alatt élt, HTTPS-sel.
- A csupasz domain: a Rackhostnál nincs ALIAS, ezért használd a `www`-t, vagy költöztesd át a DNS-t (lásd a fenti megjegyzést).

### Más szolgáltatók

A `CNAME` és a `TXT` minden szolgáltatónál működik. A legtöbb szerkesztő a domain nélküli nevet kéri (`www` és
`_figala.www`), és a kimenet is így adja meg; a `figala domains status` megmutatja, mit válaszol a DNS, így látod, hogy
a rekord a megfelelő névre került-e.

## Korlátok

- Saját domain a fizetős csomagokhoz jár: Pro 1 (a +1 domain kiegészítővel több), Business 5; az ingyenes csomagban nincs,
  annak az appja a `<name>.figala.app` címen él. Egy domain a `www` címével és a többi aldomainjével együtt egynek számít.
- Egy domain egy projekthez tartozik. Eltávolítás után 30 napig a szervezeted számára fenntartjuk, hogy közben senki más
  ne igényelhesse.
- Belépés előtti telepítéskor nem lehet domaint hozzáadni: előbb vedd át az appot ([Telepítés belépés előtt](claim.md)).
