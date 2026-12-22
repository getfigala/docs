---
description: Telepítsd az első appodat a Figalán az ügynököddel vagy egyetlen paranccsal, még mielőtt fiókod lenne, aztán vedd át.
nav: Az első appod telepítése
updated: 2026-11-20
source: index.md
source_hash: 88a19fbe4f6a942b
translation: machine
---
# Az első appod telepítése

<!-- box: fit -->

### Mire való a Figala

Teljes appokra: webes szolgáltatások, háttérfolyamatok (workerek), időzített feladatok, Postgres időpontra visszaállítással, fájltár és
app-levél egy projektben, fix havi áron, az adatokkal az EU-ban (Nuremberg). Mindezt az AI-ügynököd is el tudja végezni.

### Mire nem való

GPU-s munkára és AI-modellek futtatására, peremfüggvényekre, postafiókokra és hírlevelekre. Egy kérés legfeljebb 125 másodpercig tarthat,
egy feltöltés pedig legfeljebb 100 MB lehet.

<!-- /box -->

Ez az oldal elvezet az első élő appodig. Két út van: az ügynököd telepíti, vagy te futtatsz egy parancsot. Mindkettő
fiók nélkül indul; a végén kapsz egy linket, amely a fiókodba teszi a projektet.

## 1. Kösd be az ügynöködet

A helyi MCP-szerver a `figala` parancs része, ezért először ezt tedd fel (Node.js 22 vagy újabb):

```bash
npm i -g figala
```

Aztán add hozzá az ügynöködhöz:

<!-- tabs -->

#### Claude Code

```bash
claude mcp add --scope user figala -- figala mcp
```

#### Codex

```bash
codex mcp add figala -- figala mcp
```

#### Cursor

```json ~/.cursor/mcp.json
{ "mcpServers": { "figala": { "command": "figala", "args": ["mcp"] } } }
```

#### VS Code

```bash
code --add-mcp '{"name":"figala","type":"stdio","command":"figala","args":["mcp"]}'
```

#### claude.ai, ChatGPT

```text
https://mcp.figala.dev/mcp
```

A hosztolt szerver OAuth-tal lép be a böngészőben. Nem látja a gépedet, ezért repókat és
sablonokat telepít.

<!-- /tabs -->

Más ügynökök és a skilleket tartalmazó pluginek: [Az ügynököd bekötése](agents.md).

## 2. Kérd meg, hogy telepítse

Nyisd meg az app mappáját az ügynöködben, és írd be:

<!-- prompt -->

> Tedd ki ezt az appot a Figalára.

<!-- /prompt -->

Az ügynök beolvassa a mappát, ír egy `figala.toml` fájlt, ha az appnak szüksége van rá, majd telepít. Ha az appnak adatbázis kell,
létrehoz egyet, és a címét változóként átadja az appnak. A build azonnal elindul, fiók nélkül.

## 3. Vedd át a projektet

A végén az ügynök ad egy átvételi linket. Nyisd meg, lépj be GitHubbal, Google-lel vagy e-maillel, és a projekt a tiéd.

1. **Nyisd meg a linket.** Megmutatja, mi lett telepítve: a szolgáltatásokat, az adatbázist, a címet.
2. **Lépj be vagy regisztrálj.** A projekt ingyenes projektként átkerül a személyes szervezetedbe, a `<name>.figala.app` címen.
   Nem kell kártya; a saját domain és a soha el nem alvó app a Pro csomaggal jár.
3. **Kész.** Kösd be a GitHubot, és minden push telepít.

A belépés előtt telepített app egy órát vár rád; egy átvételi link 15 percig érvényes, és a `figala claim` újat ad.
Bővebben: [Telepítés belépés előtt](claim.md).

## 4. Ugyanez ügynök nélkül

Az app mappájából, anélkül, hogy bármit feltennél:

```bash
npx figala deploy
```

A CLI becsomagolja a mappát (a `.git`, a `node_modules`, a `.env*` és a `.gitignore` által kizártak nélkül), buildeli, megvárja,
amíg él, és kiírja a címet. Minden parancsnak van `--json` kimenete; ügynök alatt vagy CI-ban soha nem tesz fel
kérdést. Ha belépés kell, 3-as kóddal lép ki, és a link a kimenetben van.

## Korlátok az első napra

| Mi | Korlát | Mit tegyél |
|---|---|---|
| Kérés törzse | 100 MB | A nagy fájlokat egy előre aláírt URL-lel töltsd fel közvetlenül a fájltárba. |
| Válaszidő | 125 s | A válasznak addig el kell indulnia; a hosszabb munka egy feladatba vagy egy háttérfolyamatba való. |
| Élő kapcsolat | 30 s | Az SSE és a WebSocket legalább ilyen gyakran küldjön heartbeatet. |
| Sütik a `figala.app` alatt | nincsenek elszigetelve | Soha ne állíts be sütit a szülő domainre; érzékeny apphoz használj saját domaint. |
| Titkok | nem a fájlban | A kulcsok és a jelszavak változók (`figala env set`), soha nem kerülnek a `figala.toml`-ba. |

Az összes korlát, őszintén: [Korlátok](limits.md).

## Merre tovább

<!-- next -->

- [Keretrendszerek](frameworks/README.md): Next.js, Nuxt, React Router, Nitro és Astro, a tesztelt konfigurációval.
- [figala.toml](figala-toml.md): szolgáltatások, adatbázisok és változók egy fájlban.
- [Saját domainek](domains.md): a beállítandó rekordok DNS-szolgáltatónként, a csupasz domainnel együtt.

<!-- /next -->
