---
description: Telepíts egy mappát, mielőtt Figala-fiókod lenne, majd vedd át az appot egy átvételi linkkel; a belépés előtti telepítés korlátai.
nav: Telepítés belépés előtt
updated: 2026-12-23
source: claim.md
source_hash: 9bff843631f19a1a
translation: machine
---
# Telepítés belépés előtt

Már azelőtt telepíthetsz egy mappát, hogy fiókod lenne. Az app buildje azonnal lefut, és az app el is indul, de csak az
tudja megnyitni, aki átveszi. Így tud egy ügynök először egy élő appot mutatni neked, és csak utána kérni, hogy regisztrálj.

```bash
npx figala deploy        # nobody signed in: deploys anyway
npx figala claim         # the link for you to take the app over
```

A helyi MCP-szerver `deploy` eszköze közvetlenül visszaadja az átvételi linket (`claim_url`).

## Mit tehetsz belépés előtt

| Igen | Nem |
|---|---|
| a mappa telepítése, akárhányszor | saját domain |
| változók beállítása | app-levél |
| adatbázis | kötet |
| a naplók olvasása | az app nyilvánossá tétele |

A mappában lévő `figala.toml` itt is érvényes, a következő korlátok között: egy szolgáltatás beállításai, egy Postgres és a
változók. Ami a belépésedig várat magára (további szolgáltatások, kötetek, fájltár, levelezés, saját domainek), az kimarad, és
az eredményben a `config.warnings` minden ilyen részt megnevez. A CLI a 0.3.0-s verziótól működik így; a korábbi verziók belépés
előtt figyelmen kívül hagyják a fájlt.

Az app címe kezdettől fogva működik, de az átvételig az átvevőn kívül mindenki egy semleges oldalt lát.

## A szabályok

- **Egy óra.** Az az app, amelyet senki nem vesz át, egy óra után törlődik.
- **Az átvételi link 15 percig működik.** Ha újat kérsz (`figala claim`), az előző érvényét veszti, ezért az ügynök
  akkor hozza létre, amikor készen állsz a megnyitására.
- **Az kapja meg az appot, aki elfogadja a linket.** Ne továbbítsd; az ügynök változtatás nélkül adja át neked, és ő maga
  soha nem nyitja meg.
- **Az átvétel után** az app ingyenes projekt a személyes szervezetedben, az általad választott címen
  (`<name>.figala.app`); egy rövid tartalom-ellenőrzés után bárki megnyithatja. Bankkártya nem kell. Az ügynök ideiglenes
  hozzáférése megszűnik: a folytatáshoz belép (`figala login`).
- **Napi korlát** érvényes hálózati címenként, és a platform elutasíthatja a belépés előtti telepítéseket, amikor
  leterhelt (`sandbox.daily_limit`, `sandbox.no_capacity`). A belépés utáni telepítésekre nincs ilyen korlát.

## Ügynököknek

```bash
figala deploy --json           # result: url, claim_url (or run figala claim --json)
figala claim --wait --json     # waits until the user claimed it (--timeout, default 900 s)
figala claim --status --json   # active, claimed or expired
```

A mögötte álló API: a `POST https://api.figala.dev/v1/sandbox/deployments` hitelesítés nélkül visszaadja a telepítést
és egy ideiglenes `agent_token` értéket; a `PUT /v1/projects/{project_id}/config` ezzel a tokennel alkalmazza egy
`figala.toml` szövegét; a `POST /v1/sandbox/deployments/{id}/claim` a következőket adja vissza: `claim_url`, `user_code`, `expires_in`
és `interval`. Kérdezd le a `GET /v1/sandbox/deployments/{id}` végpontot `interval` másodpercenként, amíg a `status` értéke `claimed` nem lesz. A teljes
belépési útmutató ügynököknek: `https://figala.dev/auth.md`.
