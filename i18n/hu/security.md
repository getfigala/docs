---
description: Hogyan jelents be biztonsági sérülékenységet a Figala platformon, a CLI-ban vagy az MCP-szerverben, mit kezdünk a bejelentéssel, mely CLI-verziók kapnak javítást, és hol van az SBOM.
updated: 2026-12-16
source: security.md
source_hash: e219721715e27a66
translation: machine
---
# Biztonság

Ha sérülékenységet találtál a Figala platformon, először nekünk szólj, és adj időt a javításra. Ez az oldal leírja, hogyan, és mire
számíthatsz tőlünk.

## Sérülékenység bejelentése

Írj a **support@figala.dev** címre, a tárgyban szerepeljen a „Security” szó. Írd meg benne:

- mit érint (figala.dev, a vezérlőpult, az API, egy `figala.app` alatti cím, a CLI, az MCP-szerver, az ügynök-plugin),
  és ha a CLI-ról van szó, a verziót;
- a reprodukálás lépéseit, és hogy mit nyer vele egy támadó;
- hogy szóltál-e már másnak, és mikor tervezed a közzétételt.

Kérjük, a részleteket ne írd bele nyilvános GitHub-issue-ba.

| Mi | Határidő |
|---|---|
| visszaigazoljuk, hogy megérkezett a bejelentés | 2 munkanap |
| megírjuk, hogy reprodukálni tudjuk-e, és szerintünk mennyire súlyos | 10 munkanap |
| kijavítjuk a kritikus vagy magas súlyosságú hibát | amilyen gyorsan csak tudjuk, és megírjuk az időpontot |
| biztonsági közleményt adunk ki, és ha szeretnéd, feltüntetünk téged | amikor megjelent a javítás; alapértelmezés szerint legkésőbb 90 nappal a bejelentésed után, korábban, ha már kihasználják |

Ugyanez a cím szerepel a [/.well-known/security.txt](https://figala.dev/.well-known/security.txt) fájlban is.

## Hatókörbe tartozik

- figala.dev, a vezérlőpult, az API (`/v1`), a távoli MCP-szerver (`/mcp`), a belépés;
- az ügyfelek közötti elkülönítés: ha a saját projektedből elérsz egy másik ügyfél appját, adatbázisát, fájljait, naplóit
  vagy build-gyorsítótárát, az számunkra a legfontosabb hibakategória;
- a `figala` CLI és az MCP-szervere, az ügynök-plugin és a skillek;
- egy `figala.app` alatti app platformhoz tartozó részei: az útválasztás, a TLS, az ébresztő proxy, a hibaoldalak.

**Hatókörön kívül esik:** az ügyfeleink által a Figala platformon futtatott appok kódja. Ha egy `figala.app` vagy saját domain
alatt futó app sérülékeny, szólj a tulajdonosának; ha adathalászatra vagy kártevők terjesztésére használják, jelentsd a [bejelentő űrlapon](https://figala.dev/report).

## Tesztelési szabályok

Nem lépünk fel jogi úton a jóhiszemű kutatással szemben, ha az betartja ezeket a szabályokat:

- csak a saját Fiókodat és projektjeidet használd; szinte mindenhez elég az ingyenes csomag;
- állj le, amint olyan adatot látsz, ami nem a tiéd, ne őrizd meg, és mondd el nekünk, mit láttál;
- tilos a szolgáltatásmegtagadás, a terheléses tesztelés, a spam, a social engineering és a fizikai támadás;
- tilos a `figala.app` alatti címek és a saját domainek automatizált szkennelése: ezek az ügyfeleinkhez tartoznak.

## A CLI: támogatott verziók és frissítések

- A biztonsági javítások a CLI új kiadásában jelennek meg. A legújabb verzió mindenkinek ingyenes, és ugyanazokon a rendszereken
  fut, mint a korábbiak, ezért a legújabb verziót javítjuk, a korábbi verziókra nem portoljuk vissza a javításokat.
- A CLI-hoz legalább öt évig adunk biztonsági frissítéseket: legalább 2031 decemberéig.
- A `--version` kapcsoló megmutatja a verziódat. Frissíteni az `npm install -g figala@latest` vagy a `brew upgrade figala`
  paranccsal, illetve a [telepítőszkripttel](https://figala.dev/install.sh) tudsz.
- A biztonsági közleményeket a GitHubon tesszük közzé, a [getfigala/cli](https://github.com/getfigala/cli/security/advisories) alatt.

## Szoftver-anyagjegyzék

Minden CLI-kiadáshoz tartozik egy CycloneDX formátumú SBOM: az npm-csomagban a `dist/figala.cdx.json`, a GitHubon pedig
a kiadás mellett a `figala.cdx.json` és a `figala-binaries.cdx.json`. Az ellenőrzőösszegeik a `SHA256SUMS` fájlban vannak, amelyhez
a build eredetét igazoló tanúsítvány tartozik.

## Hogyan védjük az adataidat

A technikai és szervezési intézkedéseket az
[Adatfeldolgozási szerződés](https://figala.dev/legal/dpa) 1. melléklete sorolja fel. Az appjaid sandboxa és hálózati korlátai a
[korlátok oldalán](limits.md) találhatók.
