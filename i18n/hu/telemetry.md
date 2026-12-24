---
description: Mit küld a Figala CLI és az MCP-szerverek, és mit nem. Nincs telemetria, nincs installációs azonosító, nincsenek összeomlás-jelentések; a pontos fejlécek, mi hagyja el a mappádat egy telepítéskor, és meddig őrizzük meg.
updated: 2026-12-24
source: telemetry.md
source_hash: a41c69dc55c08e98
translation: machine
---
# Mit küld a CLI

A Figala CLI-ben nincs telemetria. Nem küld használati eseményeket, installációs azonosítót vagy összeomlás-jelentéseket, és nem keres frissítéseket. Nincs
mit kikapcsolni.

Az `api.figala.dev` címhez kapcsolódik, és csak akkor, amikor egy parancsnak szüksége van a platformra: a `figala help` és a `figala --version` nem nyit kapcsolatot
(2026-12-24-én mérve, a 0.3.0 verzióval). Máshová két esetben kapcsolódik: a mappából indított telepítés az API által megadott címre
tölti fel a csomagot, a `figala db connect`, a `figala db shell` és a `figala run` pedig alagutat nyit az adatbázisodhoz.

## Minden kéréssel

- Egy `User-Agent` fejléc: a CLI verziója, az operációs rendszer és a Node.js verziója, például `figala-cli/0.3.0 (linux; node 24.22.2)`.
- A tokened, ha be vagy lépve, és a szervezet, amelyben dolgozol.

A kapcsolati naplót (IP-cím, útvonal, időpont) 30 napig őrizzük meg, biztonsági és hibaelhárítási célból.

## Mappából indított telepítéskor

- A mappa fájljai, kivéve azokat, amelyeket a `.gitignore` és a `.figalaignore` kihagy. A `.git`, a `node_modules`, a `.figala` és minden `.env*` fájl
  mindig a gépeden marad.
- Fiók nélkül ([telepítés belépés előtt](claim.md)) a CLI verziója és a CLI-t futtató ügynök neve is, ha az ügynök ezt
  egy környezeti változóban megadja (`claude-code`, `codex`, `cursor`), egyébként `figala-cli`. Ezek az IP-címeddel együtt a napi korlát
  betartatására szolgálnak, és 30 nap után töröljük őket.

## Az MCP-szerverek

- **Helyi** (`figala mcp`): ez maga a CLI, tehát minden fent leírt érvényes rá. Nem küldi el a beszélgetésedet vagy a promptjaidat; egy eszközhívás
  csak a saját paramétereit küldi el.
- **Hosztolt** (`mcp.figala.dev`): megkapja az ügynököd eszközhívásait a paramétereikkel együtt, valamint az általad engedélyezett kliens
  nevét. Nem látja a gépedet vagy a beszélgetést.

Az ember vagy ügynök által végzett módosítások egy évig szerepelnek a szervezeted auditnaplójában: melyik személy vagy token, mit, mikor és melyik
IP-címről módosított.

## A gépeden

- `.figala/` a projektben: melyik projekthez tartozik a mappa. Belépés előtt az ideiglenes app tokenje is.
- A belépési token a rendszer kulcstárában; kulcstár nélkül egy fájlban, amelyet csak te tudsz olvasni.

A CLI és a helyi MCP-szerver forráskódja nyilvános: [github.com/getfigala/cli](https://github.com/getfigala/cli). Az általunk kezelt adatok
teljes listáját az [adatkezelési tájékoztatóban](https://figala.dev/legal/privacy) találod.
