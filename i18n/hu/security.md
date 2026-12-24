---
description: Hogyan jelents be biztonsági sérülékenységet a Figalában, a CLI-ben vagy az MCP-szerverben, mit teszünk a bejelentéssel, mely CLI-verziók kapnak javítást, és hol található az SBOM.
updated: 2026-12-24
source: security.md
source_hash: fd108bbde9489132
translation: machine
---
# Biztonság

Ha sérülékenységet találtál a Figalában, először nekünk szólj, és adj időt a javításra. Ez az oldal leírja, hogyan teheted meg, és mire
számíthatsz tőlünk.

## Sérülékenység bejelentése

Írj a **support@figala.dev** címre, a tárgyban a "Security" szóval. Írd meg:

- mit érint a hiba (figala.dev, az irányítópult, az API, egy `figala.app` alatti cím, a CLI, az MCP-szerver, az
  ügynökplugin), és a CLI esetében a verziót is;
- a reprodukálás lépéseit, és azt, hogy mit nyer vele egy támadó;
- szóltál-e már másnak, és mikor tervezed nyilvánosságra hozni.

Kérjük, a részleteket ne írd le nyilvános GitHub issue-ban.

| Amit teszünk | Határidő |
|---|---|
| visszaigazoljuk, hogy a bejelentés megérkezett | 2 munkanap |
| megírjuk, hogy reprodukálni tudjuk-e a hibát, és mennyire tartjuk súlyosnak | 10 munkanap |
| kijavítjuk a kritikus vagy magas súlyosságú hibát | amilyen gyorsan csak tudjuk, és megírjuk a dátumot |
| biztonsági közleményt adunk ki, és ha szeretnéd, feltüntetjük benne a neved | amikor a javítás megjelent; alapesetben legkésőbb 90 nappal a bejelentésed után, korábban, ha a hibát kihasználják |

Ugyanez a cím szerepel a [/.well-known/security.txt](https://figala.dev/.well-known/security.txt) fájlban is.

## Mire terjed ki

- a figala.dev, az irányítópult, az API (`/v1`), a távoli MCP-szerver (`/mcp`), a belépés;
- az ügyfelek közötti elkülönítés: számunkra az a legfontosabb hibatípus, ha a saját projektedből eléred egy másik ügyfél
  appját, adatbázisát, fájljait, naplóit vagy build-gyorsítótárát;
- a `figala` CLI és az MCP-szervere, az ügynökplugin és a skillek;
- a `figala.app` alatti appok platformhoz tartozó részei: az útválasztás, a TLS, az ébresztő proxy, a hibaoldalak.

**Nem terjed ki:** az ügyfeleink által a Figalán futtatott appok kódjára. Ha egy `figala.app` alatti vagy saját domainen futó app
sérülékeny, szólj a tulajdonosának; ha adathalászatra vagy kártevő terjesztésére használják, használd a [bejelentő űrlapot](https://figala.dev/report).

## A tesztelés szabályai

Nem teszünk jogi lépéseket az olyan jóhiszemű kutatás ellen, amely betartja ezeket a szabályokat:

- csak a saját fiókodat és projektjeidet használd; az ingyenes csomag szinte mindenre elég;
- azonnal állj le, ha olyan adatot látsz, amely nem a tiéd, ne őrizd meg, és írd meg nekünk, mit láttál;
- tilos a szolgáltatásmegtagadási támadás, a terheléses tesztelés, a spam, a pszichológiai manipuláció és a fizikai támadás;
- tilos a `figala.app` alatti címek és a saját domainek automatizált szkennelése: ezek az ügyfeleinkhez tartoznak.

## A CLI: támogatott verziók és frissítések

- A biztonsági javítások a CLI új kiadásában jelennek meg. A legújabb verzió mindenkinek ingyenes, és ugyanazokon a rendszereken fut,
  mint a korábbiak, ezért a legújabb verziót javítjuk, és a javításokat nem visszük át régebbi verziókba.
- A CLI-t legalább öt évig támogatjuk biztonsági frissítésekkel: legalább 2031 decemberéig.
- A `--version` kapcsoló megmutatja, melyik verziót használod. Frissíteni az `npm install -g figala@latest` vagy a `brew upgrade figala` paranccsal, illetve a
  [telepítőszkripttel](https://figala.dev/install.sh) tudsz.
- A biztonsági közlemények a GitHubon, a [getfigala/cli](https://github.com/getfigala/cli/security/advisories) alatt jelennek meg.

## Szoftver-anyagjegyzék (SBOM)

Minden CLI-kiadáshoz tartozik CycloneDX formátumú SBOM: a `dist/figala.cdx.json` az npm-csomagban, valamint a
`figala.cdx.json` és a `figala-binaries.cdx.json` a GitHubon, a kiadás mellett. Az ellenőrzőösszegeik a `SHA256SUMS` fájlban vannak, amelyhez
a build eredetét igazoló tanúsítvány (build provenance attestation) tartozik.

## Hogyan védjük az adataidat

A technikai és szervezési intézkedéseket az [adatfeldolgozási szerződés](https://figala.dev/legal/dpa) 1. melléklete
sorolja fel. Azt, hogy mi választja el egymástól az ügyfeleket, és mit tesztelünk, az utolsó futás dátumával együtt
a [figala.dev/security](https://figala.dev/security) oldalon találod. A cég, az összes szolgáltató, amely hozzáfér az
adataidhoz, és az, ami még hiányzik, a [figala.dev/trust](https://figala.dev/trust) oldalon szerepel. A titkoknak külön oldaluk van:
[Hogyan kezeljük a titkokat](secrets.md). Az appjaid sandboxát és hálózati korlátait a [korlátok oldala](limits.md) írja le.
