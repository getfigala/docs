---
description: Hogyan tárolja a Figala a titkokat. A változók titkosítása, ki olvashat el egy értéket, hol van kitakarva és hol nincs, buildek, előnézetek, ügynökök, csere kiszivárgás után, exportálás és törlés.
nav: A titkok kezelése
updated: 2026-12-24
source: secrets.md
source_hash: b75d476dd66bb26b
translation: machine
---
# A titkok kezelése

A titok olyan érték, amelyre az appodnak szüksége van, és amelyet senki másnak nem szabad látnia: API-kulcs, jelszó, aláíró kulcs. A Figalán ez egy
[változó](variables.md), és minden új változó titok, kivéve, ha a neve nyilvános előtaggal kezdődik. Ez az oldal leírja, hol tároljuk az
értéket, ki olvashatja el, és mi a teendő, ha egy titok kiszivárog.

## Hol tároljuk az értéket

| Hely | Hogyan |
|---|---|
| A platform adatbázisa | AES-256-GCM titkosítással. Minden értéknek saját adatkulcsa van, ezt a kulcsot pedig egy mesterkulcs titkosítja (burkolt titkosítás, envelope encryption). A titkosított érték a saját sorához van kötve: egy másik sorba másolva nem fejthető vissza |
| Az adatbázis biztonsági mentései | Ugyanazok a titkosított értékek. A mesterkulcs sem az adatbázisban, sem a mentéseiben nincs benne |
| A klaszter | Amíg az app fut, a változói egy Kubernetes Secretben vannak a projekt saját névterében, és a klaszter titkosítva tárolja a Secreteket |
| Az appod | A folyamat környezeti változói, egyszerű szövegként, ahogyan minden app várja őket |
| Korábbi telepítések | Minden telepítés megőrzi azoknak az értékeknek a titkosított másolatát, amelyekkel futott, így a visszaállítás a korábbi állapotában indítja el az appot |

A mesterkulcsot a Figala őrzi. Ügyfél által kezelt kulcs nincs: azokat az adatokat, amelyeket a Figala nem olvashat el, titkosítsd
a böngészőben vagy a saját oldaladon, olyan kulccsal, amelyet soha nem tárolsz itt.
A [Ki üzemelteti a Figalát](https://figala.dev/trust) oldal elmagyarázza, mit jelent ez.

## Ki olvashat el egy értéket

| Ki | Mit kap |
|---|---|
| A változók listázása: a dashboard, `figala env`, `get_env`, `GET /v1/services/{id}/variables` | A neveket. Egy titok értéke mindenkinek `null`, a tulajdonosoknak is |
| `figala run`, `figala db connect` | Az értékeket, egyetlen helyi parancshoz vagy kapcsolathoz. Tulajdonos vagy admin kell hozzá, vagy egy `admin` hatókörű token, és minden használat bekerül az auditnaplóba |
| `figala export` | Az értékeket, a `variables.json` fájlban és az `env/` mappában. Csak tulajdonosok és adminok indíthatják el, és minden letöltés bekerül az auditnaplóba |
| Az ügynököd MCP-n keresztül | Soha nem kap értéket. Egyetlen eszköz sem ad vissza ilyet, ezért nem kerülhet be egy beszélgetésbe |
| Az appod | A saját változóit. Másik projekt nem fér hozzájuk |
| A Figala munkatársai | A belső adminfelületen az értékek nem jelennek meg |

A módosítások a változók nevével, az értékek nélkül kerülnek be az auditnaplóba.

## Hol vannak kitakarva az értékek, és hol nincsenek

Az ismert titkok értéke helyett `[redacted]` áll a következő helyeken:

- a buildnaplóban,
- a migrációk és az egyszeri feladatok (`figala job`) naplójában,
- abban a kivonatban, amelyet az AI kap meg egy sikertelen telepítés magyarázatához. Itt a gyakori kulcsformátumokat, az URL-ekben lévő jelszavakat és
  az e-mail-címeket is eltávolítjuk, akkor is, ha soha nem voltak változóként beállítva.

**A futásidejű naplóban nincs kitakarás.** Amit az appod futás közben kiír, azt változatlanul tároljuk. Ne írj ki tokeneket, teljes
kérésfejléceket vagy a környezeti változókat.

A 4 karakternél rövidebb értékeket sehol nem takarjuk ki: a kitakarásuk olvashatatlanná tenné a naplót.

## Titkok a buildben

- A build csak a build idejére megjelölt (`--build`) és a nyilvános előtagú változókat kapja meg.
- Az érték felcsatolt titokfájlként jut el a buildhez, ezért nem íródik bele a lemezkép egyik rétegébe sem. Egy saját build
  lépésed ettől még átmásolhatja egy fájlba: ezt ne tedd.
- A `NEXT_PUBLIC_`, a `VITE_` és a többi [nyilvános előtag](variables.md#public-prefixes-and-build-time) olyan értékekhez való, amelyeket
  a böngésző megkap. Minden, aminek ilyen neve van, nyilvános.

## Előnézetek

Az előnézet a szervezet, a projekt és a saját környezete változóit kapja meg, az éles környezetét soha. Egy forkból érkező pull request
előnézete nem kap titkot sem a szervezettől, sem a projekttől, és addig nem indul el a buildje, amíg egy tulajdonos vagy
admin jóvá nem hagyja ([Előnézetek](previews.md)).

## Titok biztonságos beállítása

```bash
figala env set STRIPE_KEY --stdin < key.txt      # not visible in the process list
printf %s "$TOKEN" | figala env set API_TOKEN --stdin
```

Ha egy értéket senkinek nem kell ismernie, bízd a létrehozását a Figalára. A `figala.toml` fájlban:

```toml
[services.web.env]
SESSION_SECRET = { generate = "secret" }
```

Ne commitolj titkokat: a `figala deploy` kihagyja a feltöltésből a `.env` fájlokat.

## Ha egy titok kiszivárog

1. **Hozd létre az új kulcsot** annál a szolgáltatásnál, amelyik kiadta.
2. **Állítsd be:** `figala env set STRIPE_KEY --stdin < new-key.txt`
3. **Telepítsd újra:** `figala redeploy`. A futó példányok addig a régi értéket használják.
4. **Vond vissza a régi kulcsot** annál a szolgáltatásnál, amelyik kiadta. Ez a lépés állítja meg a visszaélést. Ha visszaállítasz egy régebbi telepítést,
   visszajön az az érték is, amellyel az a telepítés futott, ezért a régi kulcsnak már nem szabad működnie.
5. **Nézd meg az auditnaplót** a dashboardon, és keresd benne a `variables.reveal` és a `variables.update` bejegyzéseket.

Ezeket lehet lecserélni a Figalán:

| Hitelesítő adat | Hogyan |
|---|---|
| API-token (`fgl_…`) | Vond vissza a dashboardon, és hozz létre egy újat. A tokenek legfeljebb 365 nap után lejárnak, és csak a hashüket tároljuk |
| SMTP hitelesítő adat | `figala mail smtp revoke <id>`, majd `figala mail smtp create` |
| Egy bucket kulcsai | `POST /v1/buckets/{id}/keys`, vagy a bucket oldala a dashboardon |
| Generált titok | `figala env set SESSION_SECRET --stdin` egy új értékkel |
| Adatbázis jelszava | Még nem érhető el. Az internet felőli hozzáférés alapértelmezés szerint ki van kapcsolva, és a `figala db public off` azonnal lezárja; a klaszteren belül más projekt nem éri el az adatbázist |

## Exportálás és törlés

Az export minden titkot tartalmaz, mert a projekt a tiéd; a részeit titkosítva tároljuk, és olyan linkeken keresztül tölthetők le,
amelyek egy óráig működnek ([Exportálás és váltás](export.md)).

Egy projekt törlése után a változóit 7 napig titkosítva megőrizzük, hogy a projekt helyreállítható legyen, utána pedig véglegesen
töröljük őket.

## Hiba bejelentése

Ha egy titok olyan helyen jelenik meg, ahol ezen oldal szerint nem jelenhet meg, szólj nekünk: [Biztonság](security.md).
