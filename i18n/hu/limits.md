---
description: A Figala összes korlátja egy helyen, őszintén: a perem, a sandbox, a buildek, a memória, az adatbázisok, a naplók, a levelezés, a nevek, és amit a Figala nem csinál.
updated: 2026-12-08
source: limits.md
source_hash: b5a93828f936e12d
translation: machine
---
# Korlátok

Amire a Figala nem képes, és a számok, amelyekbe az appodnak bele kell férnie. A csomaggal növekvő korlátok az
[árak oldalon](https://figala.dev/pricing.md) vannak; ez az oldal azokat sorolja fel, amelyek mindenhol érvényesek, és hogy mit tehetsz az egyes korlátokkal.

## Kérések (a perem)

Minden kérés a Cloudflare peremén és egy Cloudflare Tunnelen keresztül jut el a Nurembergben lévő szerverekig.

| Mi | Korlát | Mit tehetsz |
|---|---|---|
| A kérés törzse | 100 MB | A nagy fájlokat töltsd fel közvetlenül a [fájltárba](storage.md#large-uploads) egy előre aláírt URL-lel. |
| Idő a válasz első bájtjáig | 125 másodperc | Streameld a választ, vagy tedd át a munkát egy [egyszeri feladatba](cli.md#figala-job) vagy egy háttérfolyamatba (worker), és kérdezd le időnként az állapotát. |
| SSE és WebSocket | nyitva maradnak, de legalább 30 másodpercenként küldj életjelet (heartbeat) | A tétlen kapcsolatot a perem lezárja. |
| Sütik a `figala.app` alatt | nincsenek elkülönítve az appok között | A `figala.app` még nem szerepel a Public Suffix Listán: soha ne állíts be sütit magára a `figala.app` domainre, és belépést vagy fizetést kezelő apphoz használd a saját domainedet. |
| A látogató címe | `CF-Connecting-IP` | Az `X-Forwarded-For` első bejegyzését a látogató írja, ezért hamisítható. |

## A sandbox

Az appok és a buildek gVisor alatt futnak, ami egy sandbox a kódod és a szerver kernelje között.

- **Nincs nyers ICMP**: a `ping` nem működik appból (a HTTP-n keresztüli elérhetőség-ellenőrzés igen).
- **Nincs Docker az appon belül**, nincsenek privilegizált konténerek és kernelmodulok.
- **A kimenő kapcsolatok csak IPv4-esek**, és a 25-ös, 465-ös és 587-es port zárva van az internet felé: a leveleket
  [app-levélként](email.md) vagy egy szolgáltató HTTP API-ján keresztül küldd.
- **A memória kemény korlát.** Ha az app túllépi, újraindul (`deploy.oom`); a számla sosem nő.
- **A musl-ra (Alpine) épített image-ek lassabbak** gVisor alatt, mint a glibc-alapúak (Debian, Ubuntu): válassz inkább glibc-alapú alap-image-et.

## Buildek

| Mi | Korlát |
|---|---|
| Gép | buildenként 2 vCPU és 2 GiB memória; a több erőforrást igénylő build `build.oom` hibával meghiúsul |
| Idő | 15 perc (`build.timeout`) |
| Feltöltés (`figala deploy`) | 100 MB tömörítve, 1 GB kicsomagolva, 100 000 fájl |
| Egy feltöltés várakozása a buildjére | 24 óra |
| Buildpercek és párhuzamos buildek | a csomagtól függ |

A függőségek gyorsítótára gyorsítja a következő buildet; egy projekt első buildje hideg build.

## Szolgáltatások

- **A memórián** egy projekt szolgáltatásai osztoznak, méret × példányszám szerint számolva, a csomag keretén belül (ingyenes: 512 MB, Pro:
  1 GB, Business: 4 GB, például két 2 GB-os példány). Egy szolgáltatás mérete `256mb`, `512mb`, `1gb`, `2gb` vagy `4gb` lehet (`size` a `figala.toml` fájlban).
- **0-10 példány** szolgáltatásonként (`replicas`). Ha nem adod meg, a csomag dönt: a Business csomagban, az éles környezetben
  egy kötet nélküli webes, statikus vagy image-alapú szolgáltatás **2 példányban fut, külön gépeken**; minden más 1 példányban fut
  (előnézetek, háttérfolyamatok, időzített feladatok, kötettel rendelkező szolgáltatások, minden más csomag). A `replicas = 1` egy példányt futtat. Egy kötettel rendelkező
  szolgáltatásnak egy példánya van, és egy új verzió rövid leállással váltja le.
- **Az időzített feladatok** ütemezése öt mezőből áll, UTC szerint.
- **Egyszeri feladatok**: projektenként egyszerre legfeljebb három, mindegyik legfeljebb egy óráig.
- **Egy régió**: Nuremberg, Németország. Nincs második régió, és nincsenek peremfüggvények.

## Adatok

- **Környezetenként egy adatbázis** (Postgres; MariaDB és Valkey a Pro csomagtól). Időpontra visszaállítás csak
  Postgresnél érhető el; MariaDB-nél az utolsó napi dump, Valkey-nél az utolsó óránkénti pillanatkép állítható vissza.
- **Az előnézeti adatbázisok** üresen indulnak, és nem készül róluk mentés.
- **Öt bucket** projektenként.
- **A naplók** 30 napig maradnak meg; az ingyenes csomagban az utolsó nap naplóiban lehet keresni. Ha túlléped a csomag havi naplómennyiségét, a hónap végéig
  minden tizedik sor marad meg; az app tovább fut.

## E-mail

Csak tranzakciós levelek: nincsenek postafiókok, nincs továbbítás, nincsenek hírlevelek és tömeges levelek. Üzenetenként egy címzett, legfeljebb
10 MB, és a csomagtól függő havi darabszám. [App-levél](email.md#limits).

## Nevek

- Egy projekt neve 3-24 karakter, egy szolgáltatásé és egy adatbázisé 1-20: `[a-z0-9-]`, betűvel kezdődik, és nem szerepelhet benne
  `--`. Egy nevet a teljes Figalán csak egyszer lehet lefoglalni, mert a cím része.
- A `www`, `api`, `app`, `admin`, `status`, `mail`, `docs` és hasonló nevek foglaltak; ahogy minden olyan szolgáltatásnév is, amely
  `pg-` előtaggal kezdődik.

## Támogatás

Az e-mailes támogatást a `support@figala.dev` címen kérheted, a Figala-fiókodhoz tartozó címről (így ismerjük fel a
csomagodat). A Pro, a Studio és az Agency csomag 1 munkanapon belül kap választ, a Business csomag 4 munkaórán belül, a
sor elején. A munkaidő hétfőtől péntekig 9:00-17:00, magyar idő szerint (Europe/Budapest), a magyarországi munkaszüneti napok kivételével;
egy munkanap 8 munkaóra. Az ingyenes csomaghoz nem jár e-mailes támogatás: a dokumentáció és a hibamagyarázat segít
(a `figala deploy` kiírja, ha egy telepítés meghiúsul; MCP-n keresztül az `explain_failure`). Fizetős szakértői segítség a vezérlőpulton érhető el, a meghiúsult telepítés mellett.

Egy meghiúsult telepítés oldalán a vezérlőpult egy AI-rendszert is megkérdezhet, hogy miért hiúsult meg. Ez AI-ként van jelölve, és a
nyelvi modell (Anthropic, az Egyesült Államokban) megkapja a telepítés naplóinak végét, vagyis az utolsó 100 sort a projekted
titkai nélkül, valamint a szabályalapú diagnózist. A nyelveden válaszol, és tévedhet. Telepítésenként egy válasz, szervezetenként havonta
legfeljebb 10 előfizetés nélkül és 50 előfizetéssel; a számláló minden hónap 1-jén nullázódik (UTC). Az ügynökök a szabályalapú
`explain_failure`-t használják: ők maguk is nyelvi modellek.

## Amit a Figala nem csinál

GPU-k és AI-modellek futtatása, peremfüggvények, Windows-konténerek, postafiókok és e-mail-továbbítás, a DNS-zónád kezelése,
valamint 24/7 telefonos támogatás. A Figala egyelőre nem vásárol neked domaint.
