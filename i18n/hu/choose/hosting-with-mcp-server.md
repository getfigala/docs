---
description: Tizenhét hosztingplatform hivatalos MCP-szerverrel, aszerint összehasonlítva, hogy mire képes vele egy ügynök: helyi mappa telepítése, naplók olvasása, visszaállítás, Postgres létrehozása és időpontra visszaállítása.
nav: Hoszting MCP-szerverrel
updated: 2026-12-23
source: choose/hosting-with-mcp-server.md
source_hash: ece929726d875520
translation: machine
---
# Alkalmazás-hoszting olyan MCP-szerverrel, amely telepít, naplókat olvas és visszaállít

**Röviden.** Ma már szinte minden alkalmazásplatformnak van hivatalos MCP-szervere, így egy ügynök, például a Claude Code, a Cursor vagy
a Codex, a legtöbbjükre tud telepíteni. Abban különböznek, hogy mi történik, ha valami elromlik. Egy korábbi
verzióra való visszatéréshez a Vercel, a Pethost és a Figala esetében találtunk dokumentált eszközt. Postgres-adatbázis időpontra visszaállításához
a Railway, a Fly.io, a Sliplane és a Figala esetében találtunk ilyet. Ha a projekted egy mappa Git-repository nélkül, ezeket nézd meg: Netlify,
Railway, Heroku, Koyeb, Pethost, Hostim.dev vagy Figala.

Ezt az oldalt a Figala írta. A többiekre vonatkozó tények a saját dokumentációjukból, repositoryjaikból és közzétett
csomagjaikból származnak, ezeket 2026. december 23-án olvastuk, és a [Források](sources.md#hosting-with-an-mcp-server) között soroljuk fel.

## Az összehasonlítás

Az **igen** azt jelenti, hogy van rá eszköz vagy a szolgáltatótól származó állítás. A **részben** azt jelenti, hogy korlátozással működik, ezt
a táblázatok alatt magyarázzuk el. A **nincs dokumentálva** azt jelenti, hogy egyik irányban sem találtunk állítást: ettől még működhet.

### Telepítés, naplók és visszatérés

| Platform | Helyi mappát telepít | Futásidejű és build naplók | Visszatér egy korábbi verzióra |
|---|---|---|---|
| **Figala** | igen, a helyi szerver | mindkettő | igen, `rollback` |
| **Vercel** | részben: fájltartalmak, legfeljebb 300 fájl és 4 MiB | mindkettő | igen, `request_rollback` |
| **Netlify** | igen | kérésnaplók | nincs dokumentálva |
| **Render** | nincs dokumentálva | mindkettő | nincs dokumentálva |
| **Railway** | igen, a helyi szerver | mindkettő | nincs dokumentálva |
| **Fly.io** | nincs dokumentálva | mindkettő | részben: egy korábbi commit vagy image telepítése |
| **Heroku** | igen, a helyi szerver | futásidejű | nincs dokumentálva |
| **Cloudflare** | nincs dokumentálva | mindkettő | igen a Pages esetében, egy általános eszközzel |
| **DigitalOcean** | nincs dokumentálva | mindkettő | nincs dokumentálva |
| **Northflank** | nincs dokumentálva | igen, `diagnose` | nincs dokumentálva |
| **Koyeb** | igen | mindkettő | nincs dokumentálva |
| **Zeabur** | nincs dokumentálva | mindkettő | nincs dokumentálva |
| **Sliplane** | nincs dokumentálva | futásidejű | részben: egy korábbi image-címke telepítése |
| **Clever Cloud** | nem | futásidejű | részben: egy korábbi commit telepítése |
| **Pethost** | igen | mindkettő | igen, `DeployProject` egy korábbi telepítéssel |
| **Nodion** | részben: push a platform Git remote-jára | igen | nincs dokumentálva |
| **Hostim.dev** | igen | mindkettő | nincs dokumentálva |

### Adatbázis és domain

| Platform | Postgrest hoz létre | Időpontra visszaállítja a Postgrest | Saját domaint ad hozzá |
|---|---|---|---|
| **Figala** | igen | igen, egy új adatbázisba | igen |
| **Vercel** | nincs dokumentálva | nincs dokumentálva | igen |
| **Netlify** | részben: csak útmutatás | nincs dokumentálva | nincs dokumentálva |
| **Render** | igen | nincs dokumentálva | nincs dokumentálva |
| **Railway** | igen | igen, a Pro csomagban, ha előzőleg bekapcsolták | igen, a helyi szerver |
| **Fly.io** | igen | igen, egy új klaszterbe | nem, a tanúsítványok csak olvashatók |
| **Heroku** | részben: egy általános kiegészítő-eszköz | nincs dokumentálva | nincs dokumentálva |
| **Cloudflare** | nincs dokumentálva (a D1 SQLite) | nincs dokumentálva a Postgres esetében | igen |
| **DigitalOcean** | igen | nincs dokumentálva | igen |
| **Northflank** | igen | nincs dokumentálva | nincs dokumentálva |
| **Koyeb** | nincs dokumentálva | nincs dokumentálva | nincs dokumentálva |
| **Zeabur** | részben: sablonból | nincs dokumentálva | igen |
| **Sliplane** | igen | igen, egy új adatbázisba | igen |
| **Clever Cloud** | igen, egy általános eszközzel | nincs dokumentálva | igen, egy általános eszközzel |
| **Pethost** | igen | nincs dokumentálva; pillanatképeket állít vissza | igen |
| **Nodion** | igen | nincs dokumentálva | nincs dokumentálva |
| **Hostim.dev** | igen | nem | igen |

### Címek

| Platform | A szerver címe vagy parancsa |
|---|---|
| **Figala** | `https://mcp.figala.dev/mcp`, vagy `figala mcp` a saját gépeden |
| **Vercel** | `https://mcp.vercel.com` |
| **Netlify** | `https://mcp.netlify.com/mcp`, vagy `npx -y @netlify/mcp` |
| **Render** | `https://mcp.render.com/mcp` |
| **Railway** | `https://mcp.railway.com`, vagy `railway mcp local` |
| **Fly.io** | `https://mcp.fly.io` |
| **Heroku** | `https://mcp.heroku.com/mcp`, vagy `heroku mcp:start` |
| **Cloudflare** | `https://mcp.cloudflare.com/mcp` |
| **DigitalOcean** | `https://mcp.digitalocean.com/mcp` |
| **Northflank** | `https://mcp.northflank.com/mcp` |
| **Koyeb** | `npx -y @koyeb/mcp-server` |
| **Zeabur** | `npx @zeabur/mcp-server` |
| **Sliplane** | `https://mcp.sliplane.io` |
| **Clever Cloud** | a repositoryjából telepíthető |
| **Pethost** | `https://mcp.pethost.dev/mcp` |
| **Nodion** | `https://mcp.nodion.net/mcp` |
| **Hostim.dev** | `hostim mcp` |

A Scalingo esetében sem a dokumentációjában, sem a GitHub-szervezetében nem találtunk hivatalos MCP-szervert.

Az eszközlista nem azonos a teljes platformmal. A Render irányítópultján például van visszaállítás és időpontra visszaállítás is;
a táblázatok csak azt mutatják, mit tudnak a dokumentált MCP-eszközök. A Railway két szervert kínál, eltérő eszközökkel. A Cloudflare, a Clever Cloud
és a Northflank általános eszközt is ad, amely az API-juk nagyobb részét éri el, mint a megnevezett eszközök.

## Mit ellenőrizz, mielőtt egy ügynökre bízod a telepítést

1. **Látja a fájljaidat?** Egy távoli szerver nem tudja olvasni a gépedet. Vagy Git-repositoryban van a projekt, vagy
   helyi szerverre, illetve CLI-re van szükséged.
2. **El tudja olvasni, miért hiúsult meg egy telepítés?** A build napló és a futásidejű napló nélkül az ügynök csak találgat.
3. **Vissza tudja vonni?** Keresd az alkalmazás visszaállítását és az adatbázis visszaállítását. Ez két külön dolog: az előző
   verzióra való visszatérés nem hozza vissza a törölt sorokat.
4. **Ki hagyja jóvá a romboló lépéseket?** Az ügynöknek meg kell kérdeznie téged az alkalmazás visszaállítása, az adatbázis visszaállítása vagy egy törlés előtt.
5. **Ki költhet?** Használatalapú számlázásnál egy olyan ügynök, amely szolgáltatásokat ad hozzá vagy ciklusban telepít, megváltoztatja a számládat.
6. **Eljutnak a titkok a modellhez?** Minden, amit egy eszköz visszaad, bekerül a modell kontextusába.

## Így működik a Figala platformon

Az eszközök mindkét szerveren ugyanazok; az [MCP-referencia](../mcp.md) mindegyiket felsorolja a paramétereikkel együtt.

| Lépés | Eszköz |
|---|---|
| Mappa, repository vagy sablon telepítése | `deploy` |
| Várakozás az eredményre, a hiba okának kiolvasása | `deployment_status`, `explain_failure` |
| A futásidejű napló vagy egy build napló olvasása | `logs` |
| Visszatérés egy korábbi telepítésre | `rollback` (te hagyod jóvá) |
| Adatbázis létrehozása, csak olvasható lekérdezése | `add_database`, `query_database` |
| Időpontra visszaállítás, egy új adatbázisba a régi mellé | `restore_database` |
| Domain hozzáadása, levélküldés beállítása az alkalmazásból | `add_domain`, `mail_setup` |

- **Pénz:** egyetlen Figala-eszköz sem tud fizetni, csomagot váltani vagy projektet törölni. Az ügynök ehelyett egy linket ad neked. A
  csomagnak fix ára van, ezért a ciklusban ismétlődő telepítések nem változtatják meg a számlát.
- **Titkok:** egyetlen eredmény sem tartalmazza titok, jelszó vagy token értékét.
- **Mielőtt fiókod lenne:** a helyi szerver először telepíti a mappát, majd ad egy linket, amellyel átveheted az alkalmazást.
  [Telepítés belépés előtt](../claim.md).

Ha ki szeretnéd próbálni, telepítsd a CLI-t, és add hozzá a szervert a Claude Code klienshez:

```bash
npm i -g figala
claude mcp add --scope user figala -- figala mcp
```

A többi klienst a [Kösd be az ügynöködet](../agents.md) oldalon találod. Ezután kérd ezt:

<!-- prompt -->

> Telepítsd ezt az alkalmazást a Figala platformra egy Postgres-adatbázissal, és szólj, amikor már él.

<!-- /prompt -->

## Mikor illik hozzád jobban egy másik platform

- **Az alkalmazásod egy Next.js frontend, amelynek peremhálózatra vagy sok régióra van szüksége:** Vercel. A Figala egyetlen régióban fut,
  ez Nuremberg.
- **Már a Railway, a Render vagy a Fly.io platformját használod:** a szervereik lefedik a telepítést, a naplókat és az adatbázisokat. Egy MCP-szerver önmagában
  nem ok a költözésre.
- **Workers alapokra építesz:** Cloudflare.
- **Egy teljes szervert szeretnél sok kis projekthez:** a Pethost fix áron árulja.

## Kérdések

### Jobb egy MCP-szerver egy ügynöknek, mint egy CLI?

Egy terminálban futó ügynöknél a kettő közel áll egymáshoz: egy JSON-kimenetű CLI-t ugyanolyan jól tud futtatni. Az MCP-szerver ott segít, ahol
nincs terminál (claude.ai, ChatGPT), és magától leírja az eszközeit a modellnek. A Figala mindkettőt kínálja, ugyanazokkal a
funkciókkal.

### Vissza tud állítani az ügynök magától?

A Figala platformon el tudja indítani a visszaállítást, és te hagyod jóvá. A Claude Code minden hívásnál megkérdez; ember nélküli futtatásnál
elutasítja a lépést, és semmi sem változik.

### Mely kliensek működnek?

Minden olyan kliens, amely támogatja az MCP-t HTTP-n vagy stdión keresztül. A Figala működését a Claude Code, a Codex és a claude.ai kliensekkel ellenőriztük.
