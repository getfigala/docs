---
description: Telepíts egy mappát, mielőtt Figala-fiókod lenne, majd vedd át az appot egy átvételi linkkel; a belépés előtti telepítés korlátai.
nav: Telepítés belépés előtt
updated: 2026-11-20
source: claim.md
source_hash: 54eeb118d927e7ed
translation: machine
---
# Telepítés belépés előtt

Egy mappát akkor is telepíthetsz, ha még nincs fiókod. Az app azonnal buildelődik és fut, de csak az nyithatja meg,
aki átveszi. Így tud egy ügynök előbb egy élő appot megmutatni neked, és csak utána megkérni, hogy regisztrálj.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

A helyi MCP-szerver `deploy` eszköze közvetlenül visszaadja az átvételi linket (`claim_url`).

## Mit tehetsz belépés előtt

| Igen | Nem |
|---|---|
| a mappa telepítése, újra és újra | saját domain |
| változók beállítása | app-levél |
| adatbázis | kötet |
| a naplók olvasása | az app nyilvánossá tétele |

Az app címe kezdettől működik, de az átvételig az átvevőn kívül mindenki egy semleges oldalt lát.

## A szabályok

- **Egy óra.** Az az app, amelyet senki nem vesz át, egy óra után törlődik.
- **Egy átvételi link 15 percig érvényes.** Ha újat kérsz (`figala claim`), az előző érvényét veszti, ezért az ügynök
  akkor hozza létre, amikor készen állsz megnyitni.
- **Azé az app, aki elfogadja a linket.** Ne továbbítsd; az ügynök változatlanul adja át neked, és maga soha nem nyitja
  meg.
- **Az átvétel után** az app egy ingyenes projekt a személyes szervezetedben, az általad választott címen
  (`<name>.figala.app`); egy rövid tartalomellenőrzés után bárki megnyithatja. Bankkártyára nincs szükség. Az ügynök
  ideiglenes hozzáférése megszűnik: a folytatáshoz be kell lépnie (`figala login`).
- **Napi korlát** érvényes hálózati címenként, és terhelt időszakban a platform elutasíthatja a belépés előtti
  telepítéseket (`sandbox.daily_limit`, `sandbox.no_capacity`). A belépés után indított telepítésekre nincs ilyen korlát.

## Ügynököknek

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

A mögötte álló API: a hitelesítés nélküli `POST https://api.figala.dev/v1/sandbox/deployments` visszaadja a telepítést
és egy ideiglenes `agent_token` értéket; a `POST /v1/sandbox/deployments/{id}/claim` a `claim_url`, `user_code`,
`expires_in` és `interval` értékeket adja vissza. Kérdezd le a `GET /v1/sandbox/deployments/{id}` végpontot `interval`
másodpercenként, amíg a `status` értéke `claimed` nem lesz. A teljes belépési útmutató ügynököknek:
`https://figala.dev/auth.md`.
